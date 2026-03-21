> **Configured .bash_profile and database-specific profile (.prod_profile) to manage Oracle environment variables and simplify daily DBA operations.**

**1. Backup Existing .bash_profile**

Before making any changes, take a backup:
`cp .bash_profile .bash_profile_bkp`

<img width="1440" height="116" alt="Screenshot 2026-03-21 at 4 43 11 PM" src="https://github.com/user-attachments/assets/2ca6a725-e278-4423-a233-4f6bb82b19b6" />

**2. Configure .bash_profile**

Edit the file: `vi .bash_profile`
<img width="1440" height="900" alt="Screenshot 2026-03-21 at 4 45 33 PM" src="https://github.com/user-attachments/assets/24e728f1-3351-40ae-b498-44db27edf52e" />

**3. Create Database Profile (.prod_profile)**

Create: `vi .prod_profile`

<img width="1440" height="900" alt="Screenshot 2026-03-21 at 4 47 57 PM" src="https://github.com/user-attachments/assets/594d4274-d543-42e7-8212-871ee158dce8" />

Why OPatch and JDK paths were added:

While executing opatch commands (like opatch version, opatch lsinventory), the system was unable to locate a valid JDK, as it was not natively configured for the environment.

To resolve this:
* OPATCH_JL_JDK_BIN was set to explicitly point to the JDK inside ORACLE_HOME
* OPatch path was added to PATH to allow execution without full path

This ensures OPatch runs successfully without Java-related errors.

**4. Apply Configuration**

`source .prod_profile` `source .bash_profile`

<img width="1440" height="275" alt="Screenshot 2026-03-21 at 4 58 06 PM" src="https://github.com/user-attachments/assets/aab4f85f-7ca0-43c3-bcd3-05d9cf3582aa" />

**5. Verification**

<img width="1440" height="411" alt="Screenshot 2026-03-21 at 4 59 41 PM" src="https://github.com/user-attachments/assets/62e67bb6-1203-410a-b135-550a546911d8" />
