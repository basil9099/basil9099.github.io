---
title: "One Missing intval(): Pre-auth SQL Injection in airScore"
date: 2026-12-12
author: "Angus Dawson"
tags: ["Vulnerability Research","SQL Injection","PHP","airScore","CWE-89","Source Review","Coordinated Disclosure"]
categories: ["Vulnerability Research"]
description: "An unauthenticated SQL injection in airScore's segment_map.php, found through GitHub code search and fixed by the maintainer"
summary: "airScore's segment_map.php dropped a raw trackid request parameter into four SQL queries with no cast, no quotes and no login check. Any visitor could read the database. Found through GitHub code search, reproduced locally, and fixed by the maintainer in 621be1e."
cover:
  image: "/images/airscore/extract-version.png"
  alt: "Error-based SQL injection leaking the MySQL version from segment_map.php"
  hidden: true
---

> **TL;DR:** [airScore](https://github.com/geoffwong/airscore), a scoring system for paragliding and
> hang gliding competitions, read the `trackid` parameter in `segment_map.php` straight from
> `$_REQUEST` and concatenated it, unquoted, into four SQL queries. The page has no authentication
> check, so anyone who can reach it can read the whole database, session tokens included. I reported
> it privately on 1 October 2026 and the maintainer fixed it on 7 November in commit
> [`621be1e`](https://github.com/geoffwong/airscore/commit/621be1e487078d268a278303e625ae0d03002c66).
>
> **Severity:** High, CVSS 3.1 7.5 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`) · **CWE-89**

## How I found it

This one didn't start with a target. It started with a script.

I'd been playing with GitHub code search as a way to find SQL injection candidates at scale: search
for a sink like `mysql_query` near a `SELECT`, then run a regex over each result to check whether a
`$variable` is being concatenated into the query. The script (`git_dorks_sqli.py`) only collects
candidates. It has no idea whether the input is user-controlled, whether something sanitises it
further up, or whether the code is even reachable. Every hit still needs a human to read it.

That reading step is where most candidates die. The value turns out to be cast with `intval()` a few
lines up, or it's a constant, or the file is a CLI migration script nobody can reach over HTTP. I
used a short checklist and went through it in order, stopping at the first "no":

1. **Reachable?** Can an attacker hit this code path over the web?
2. **Tainted?** Does attacker input reach the sink without being sanitised?
3. **Breakable?** Can the input change the meaning of the query?

airScore's `segment_map.php` got three yeses in about a minute.

## The bug

Here's the source and the sinks from `segment_map.php` at `master` (`ec4b2bb`):

```php
// segment_map.php:27
$trackid = $_REQUEST['trackid'];

// segment_map.php:32
$sql = "SELECT CTT.tasPk,C.comName,T.tasName,T.tasTaskType FROM tblCompetition C, tblComTaskTrack CTT
        left outer join tblTask T on T.tasPk=CTT.tasPk
        where C.comPk=CTT.comPk and CTT.traPk=$trackid";
$result = mysql_query($sql,$link) or die('Query failed: ' . mysql_error());

// segment_map.php:58
$sql = "SELECT * FROM tblSegment where traPk=$trackid order by wptTime";

// segment_map.php:83
$sql = "SELECT * FROM tblBucket where traPk=$trackid order by bucTime";

// segment_map.php:146 (read again further down)
$trackid = $_REQUEST['trackid'];

// segment_map.php:152
$sql = "SELECT T.*, P.*, TR.* FROM tblPilot P, tblTrack T
        left outer join tblTaskResult TR on TR.traPk=T.traPk
        where T.pilPk=P.pilPk and T.traPk=$trackid limit 1";
```

Three things line up to make this exploitable:

- **No validation.** `trackid` comes raw from `$_REQUEST`. Nothing casts it, escapes it or checks it.
- **Unquoted numeric context.** `traPk=$trackid` has no quotes around it, so there's nothing to break
  out of. Whatever you put after the number becomes part of the SQL.
- **No authentication.** Admin pages in airScore call `is_admin()` or `check_admin()` before doing
  anything. This page doesn't, so it's pre-auth.

What made it interesting is that the project already had the right rule written down. The repo has
an `INJECTION` notes file that says integer parameters must be cast to ints first, and almost
everywhere else the code follows it, using `reqival()`, a small helper that wraps `intval()`. The rule
existed and the helper existed. This file just didn't use them.

The same notes file also assumes `get_magic_quotes_gpc()` will escape request data. Magic quotes were
removed in PHP 5.4. airScore ships an `oldmysql.php` shim that reimplements the old `mysql_*`
functions on top of `mysqli`, which only makes sense on PHP 7 or 8, so nothing gets escaped
implicitly either. And escaping wouldn't have helped here anyway, because there are no quotes to
escape.

## Reproducing it

Everything below ran against a local instance built from the repository's own `docker/` image
(Ubuntu, Apache, PHP 8, MySQL 8.4) seeded with the project's `xcdb.sql` schema. I didn't touch any
hosted airScore deployment. Finding a pattern in a public repo is not permission to test someone
else's server.

**Baseline.** A normal track ID returns `200`:

![Baseline request with trackid=1 returns HTTP 200](/images/airscore/baseline-200.png)

**Break the query.** Add a single quote and the page falls over with a MySQL syntax error:

![A single quote in trackid produces a mysqli_sql_exception syntax error](/images/airscore/quote-error.png)

The `near '''` in the error is my quote arriving inside the SQL statement.

There's a small PHP 8 detail here. The code does `mysql_query(...) or die('Query failed')`, but since
PHP 8.1 mysqli throws `mysqli_sql_exception` on errors instead of returning `false`, so the `die()`
never runs. You get an uncaught exception instead. With `display_errors` on you see it in the page as
above. With it off, which is the production default, you get a blank `500` and the same exception in
Apache's error log. Either way the 200/500 split is enough to confirm the injection, so error display
is a convenience and not a requirement.

**Read data out.** My first instinct was a `UNION SELECT`, since the first query selects four columns.
That runs into a wall: the same `$trackid` goes into a `SELECT *` on `tblSegment` at line 58, which
has a different column count, so the page dies before anything reflected makes it to the output.

Error-based extraction gets around that. `extractvalue()` throws an XPath error that includes the
string you hand it, so if that string is the result of a subquery, the error message carries the data
out for you, and it does so in the first query, before line 58 is reached:

```
/segment_map.php?trackid=0+UNION+SELECT+extractvalue(1,concat(0x7e,version())),2,3,4
```

![extractvalue leaks the MySQL version through an XPATH syntax error](/images/airscore/extract-version.png)

```
/segment_map.php?trackid=0+UNION+SELECT+extractvalue(1,concat(0x7e,current_user())),2,3,4
```

![extractvalue leaks the current database user](/images/airscore/extract-user.png)

The `~` (`0x7e`) is a marker so the leaked value is easy to spot. Swapping `version()` for a subquery
against `information_schema.tables` returned real table names (`schema_version` first), and the same
technique works against any table the database user can read, including `tblUserSession`, which
holds live session tokens. I stopped at schema metadata and MySQL built-ins. There was no reason to
dump user rows to prove the point.

## Impact

An unauthenticated attacker can read anything the application's database account can read: pilot
records, competition data, user accounts and session tokens. Stolen session tokens turn this into
account takeover, admin accounts included.

All four sinks are `SELECT`s, and `mysql_query()` doesn't run stacked queries, so I didn't show a
direct write. That's why I scored Integrity and Availability as None: CVSS 3.1 **7.5**,
`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`. If the database user had the `FILE` privilege, or an admin
session was hijacked, the real-world impact would go up from there.

## The fix

The fix I suggested was a single line, written in the project's own style:

```php
$trackid = reqival('trackid');
```

The maintainer, Geoff Wong, did exactly that at both reads in `segment_map.php`, and went further. The
same commit swept two more files for bare `$_REQUEST` reads. In `task.php`, several numeric parameters
were being passed through `addslashes()`, which does nothing useful when the value is dropped into SQL
without quotes, and those now go through `reqival()` as well.

![Fix commit 621be1e: "Fix some bare REQUEST keywords (sql injection)", crediting the report](/images/airscore/fix-commit.png)

I was glad to see the follow-up sweep. The root cause was never one file. It was raw `$_REQUEST` reads
skipping a helper that already existed, so the useful fix was to go looking for other places that did
the same thing.

## Disclosure timeline

| Date | Event |
|---|---|
| 2026-09-22 | Latest `master` commit (`ec4b2bb`) at the time of testing. The vulnerable code is present there. |
| 2026-10-01 | Reported privately to the maintainer by email, with root cause, local PoC, CVSS and a suggested one-line fix. |
| 2026-11-07 | Fix committed to `master` in [`621be1e`](https://github.com/geoffwong/airscore/commit/621be1e487078d268a278303e625ae0d03002c66), crediting the report. |
| 2026-12-12 | Public write-up. |

Thanks to Geoff for taking the report seriously and fixing it properly.

## Things to remember

- **Code search finds candidates. Reading decides.** The script turned up a lot of hits and nearly all
  of them were dead on inspection. The reachable/tainted/breakable checklist is what made it possible
  to get through them quickly.
- **Look for the project's own rule, then look for where it's broken.** airScore had a written
  convention and a helper to enforce it. The bug was the one file that skipped both. When you find
  the convention, grep for the places that don't follow it.
- **`addslashes()` and quote escaping don't help in numeric context.** With no quotes in the query,
  there's nothing to escape. Cast it or bind it.
- **Don't rely on error display.** On a production config the SQL error isn't shown, but a `200` turning
  into a `500` is still a clear signal.

*Found something wrong here, or want to talk shop? I'm [@basil9099 on GitHub](https://github.com/basil9099).*
