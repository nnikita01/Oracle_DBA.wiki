### Why Do We Upgrade a Database?

We might think:

**“If database is working fine, why upgrade?”**

The answer is **Oracle Support** and **Stability**.

Just like a mobile phone gets bugs (slow performance, heating issue, security issue, app crash), Oracle Database also gets:
* Performance bugs
* Security vulnerabilities
* Memory leaks
* Internal errors
* Feature limitations

Oracle’s internal engineering team fixes these issues and releases:
* New patches
* New Release Updates (RU)
* New major versions (18c, 19c, 23ai etc.)

If we are using an older version (for example 12c) and Oracle has ended support for it, then:
* No security fixes
* No bug fixes
* No production support from Oracle
* No help in P1 / P2 incidents

So the major reason for upgrade is:

**`To continue receiving Oracle Support.`**

Oracle Support is available via:
1. MOS (My Oracle Support)
2. Oracle Support contact channels

_Companies pay annual support cost, and for that Oracle provides assistance._

### What Happens If We Don’t Upgrade?

Suppose:
* Database crashes
* Datafile gets corrupted
* Control file missing
* Instance not starting

If the database version is out of support, Oracle may not provide fixes or patches.

So before support expiry, **companies plan upgrades.**

Example:

If 12c support ends in 2026,
then before 2026 we must move to 19c.

### What is Upgradation?
Upgradation means:

Upgrading the software version only.

Example:
* OS remains same (Linux 7.9)
* Storage remains same
* Server remains same
* Only database version changes from 12c → 19c

**That is called Software Upgradation.**

### What is Migration?

Migration means:

Hardware + Software both change.

Example:
* Linux 7  → Linux 9.5
* Oracle   → PostgreSQL
* HDD      → Advanced SSD
* Server 1 → Server 2

**That is Migration.**