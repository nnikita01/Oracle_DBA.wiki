### Concept of Patching in Oracle Database

In simple terms, patching means fixing bugs.

If we take a mobile phone example, suppose we are using a Samsung phone. Over time we may face issues like slow performance, screen glitches, heating problems, application hanging, battery drain, old functionality or security vulnerabilities. All these problems are called bugs.

The mobile company has an R&D team. They identify these issues, fix them internally, and then release an update. That update contains fixes for the detected bugs. When we install that update, our phone performance improves and issues get resolved. _**That update package is called a Patch.**_

Similarly, in Oracle Database, bugs and security issues can also occur. Oracle continuously monitors, detects, and fixes such issues. Once fixes are ready, Oracle releases a Patch and recommends customers to apply it on their database environment. Applying the patch resolves performance issues, security vulnerabilities, and stability problems.

_**The process of applying a patch to Oracle software is called Patching.**_

### Oracle Release Updates (Quarterly Patches)

Oracle provides Bundle Patches, also known as Release Updates (RU), every quarter.

Typically, patches are released in:
  * January
  * April
  * July
  * October

It is up to the organization whether to apply the patch immediately or schedule it during a maintenance window. However, Oracle strongly recommends keeping systems updated for security and performance stability.

### Understanding Oracle Version Number

When we connect to the database:
```
sqlplus / as sysdba
```
We see something like:
```
19.19.0.0.0
```
Here:
* 19 → Base database version (19c)
* 19 → Release Update (RU) number

<img width="801" height="237" alt="Screenshot 2026-02-20 at 9 19 10 PM" src="https://github.com/user-attachments/assets/7ac28a84-a6d7-4211-8d52-e8274856bd8d" />

Every time we apply a new RU patch, this second number increases.

### OPatch Utility

**To apply patches in Oracle, we use a utility tool called OPatch.**

Just like we use Net Manager (netmgr) to configure listener, we use OPatch to apply patches on Oracle software.

OPatch is a command-line utility provided by Oracle. It helps in:
* Applying patches
* Rolling back patches
* Checking patch inventory
* Verifying patch status

_**The process of applying a patch using OPatch is known as Patching.**_

**Checking OPatch in Oracle Home**

* Go to Oracle Home:
```
cd $ORACLE_HOME
```
* List OPatch directory:
```
ls -ltr | grep OPatch
```
* Move into OPatch directory:
```
cd OPatch
ll
```
> OPatch is present as a utility folder inside Oracle Home.

<img width="801" height="454" alt="Screenshot 2026-02-20 at 9 25 39 PM" src="https://github.com/user-attachments/assets/795e5a03-4644-495d-ae3b-5f1b1980981b" />

### Checking OPatch Version
```
./opatch version
```
> This command shows the installed OPatch utility version.

<img width="801" height="93" alt="Screenshot 2026-02-20 at 9 27 09 PM" src="https://github.com/user-attachments/assets/0d5ebfbf-a08b-46eb-b15a-1b020ab4f7fa" />

### Checking Installed Patches details(lsinventory)
To check which patches are already applied:
```
./opatch lsinventory
```
This command shows:
* List of applied patches
* Patch numbers
* Patch description
* Installation date
* Oracle Home details

Using lsinventory, we can identify which RU patch is currently installed in the database.

**This is the standard method to verify patch history in any environment.**

<img width="1253" height="580" alt="Screenshot 2026-02-20 at 9 28 40 PM" src="https://github.com/user-attachments/assets/17b0cd17-9d02-4e67-ac6b-b1fe749272b9" />

### Requirements to Apply a Patch

Before applying a patch, two things are required:
1. The Patch file (downloaded from Oracle Support)
2. OPatch utility inside Oracle Home

**Without OPatch, we cannot apply the patch.**