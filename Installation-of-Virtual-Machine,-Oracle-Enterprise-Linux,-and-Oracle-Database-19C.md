The database software Oracle 19c is not certified on MacOS. To run it on a Mac i have to install a Linux for Arm in a virtual machine and then install Oracle 19c in there as well. Virtualization software available on Apple Silicon are: 
* Parallels
* VMWare Fusion
* Virtual Box (was available as Beta software)
* UTM as a wrapper for QEMU

I will be using UTM as a virtualization platform. The steps I used are:
1. Download and Install UTM 
2. Create a Virtual Machine (VM) and Install Oracle Enterprise Linux 8.9 for ARM
3. Install Oracle database 19C for ARM
4. Create an Oracle Database

***
### 1. Download and Install UTM
We can install UTM from the App Store also, or we can download it from the web (thats what i did) https://mac.getutm.app/

The software from the App Store and the download from the mentioned website is identical.
The installation is a typical Mac-installation. 
Just download from the App Store and install it or double click on the downloaded UTM.dmg and follow the instructions.

### 2. Create a Virtual Machine (VM) and Install Oracle Enterprise Linux 8.9 for ARM
First download the Oracle Linux (OEL) 8.9 ARM64 ISO from here (https://yum.oracle.com/oracle-linux-isos.html) and keep it aside.

_Open UTM app_

* Click on the + sign to create a new vm: 

<img width="294" height="296" alt="image" src="https://github.com/user-attachments/assets/61acc82a-5124-46d4-9bf1-a672f232a43a" />

* Click on Virtualize:

<img width="768" height="137" alt="image" src="https://github.com/user-attachments/assets/139de68f-abc9-4027-b42b-ce83a7c7d9a4" />

* Click on Linux:

<img width="768" height="108" alt="image" src="https://github.com/user-attachments/assets/a1d961c9-0764-4421-a1d9-bcbd1c088d08" />

* Click on Browse… in the section “Boot ISO image”:

<img width="768" height="134" alt="image" src="https://github.com/user-attachments/assets/6faac7a2-5b40-4439-ac10-66f435a0b4e5" />

* Select the downloaded ISO-image i downloaded from here (https://yum.oracle.com/oracle-linux-isos.html)

<img width="831" height="32" alt="Screenshot 2025-09-17 at 7 37 17 PM" src="https://github.com/user-attachments/assets/3abcb426-58c0-4b0a-b932-fb4c79ee335a" />

* Click on “Continue”:

<img width="452" height="511" alt="Screenshot 2025-09-17 at 7 38 27 PM" src="https://github.com/user-attachments/assets/f34eedd8-1733-4910-b40c-a13924e63bd4" />

* Select the amount of memory i want to provide to the VM and the CPU cores to 2 and leave the rest on its defaults. Then press “Continue”:

<img width="452" height="512" alt="Screenshot 2025-09-17 at 7 41 02 PM" src="https://github.com/user-attachments/assets/039d7bf4-e72b-4262-946a-e1e84bf786bb" />

* Specify the size of the virtual disk attached to the VM:

<img width="450" height="511" alt="Screenshot 2025-09-17 at 7 41 45 PM" src="https://github.com/user-attachments/assets/4b5eece9-daf8-4c84-81ce-d247c757f73b" />

* I do not use a shared directory:

<img width="386" height="438" alt="image" src="https://github.com/user-attachments/assets/8ea1672b-bae3-4d81-b556-de8535d17e4d" />

* Check the settings and can change some according the the need and click “Save”:

<img width="450" height="511" alt="Screenshot 2025-09-17 at 7 45 03 PM" src="https://github.com/user-attachments/assets/07cabaa3-acec-4379-bff9-5d235955f9ab" />

* Our VM is now ready for booting the first time and next click on the 'Play' button:

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 7 50 13 PM" src="https://github.com/user-attachments/assets/81bf8eda-2387-4759-b1d1-bd1778bc9d4b" />

* Select to install OEL 8.9:

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 7 50 43 PM" src="https://github.com/user-attachments/assets/d53fb163-fa5f-44ba-a939-d50f2fc80f59" />

* Choose your Language:

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 7 52 32 PM" src="https://github.com/user-attachments/assets/9cc97502-0a35-46f1-a232-f40aebf305a8" />

* Setup Keyboard and the usual other settings:

<img width="708" height="437" alt="image" src="https://github.com/user-attachments/assets/fb4299c9-4cdb-4e7e-8d5c-02071cf3e0ca" />

* Go into Software and click on 'Software Selection'

<img width="274" height="102" alt="Screenshot 2025-09-17 at 7 55 44 PM" src="https://github.com/user-attachments/assets/bdab885c-fd2d-49cd-9880-462400b74537" />

* click on Server with GUI and check on all the radio buttons completely

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 7 55 23 PM" src="https://github.com/user-attachments/assets/2e352d09-e536-4631-b5d9-ce9082befdf7" />

* then, Go into System and click on 'Installation Destination' 

<img width="301" height="114" alt="Screenshot 2025-09-17 at 7 59 01 PM" src="https://github.com/user-attachments/assets/4702877c-acdb-4371-9f5b-7b84e1117b01" />

* Select the ‘Local HARDDISK image’ and click on ‘Done’

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 01 35 PM" src="https://github.com/user-attachments/assets/4873adc4-08b7-4416-ba2f-5d05c6da3853" />

* now, go to User settings 

* and set a password for 'Root' then create a user and set password for that user:

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 03 35 PM" src="https://github.com/user-attachments/assets/123e976d-b16e-4c22-a1ec-8cf2666ac250" />

* After adjusting everything to my needs it looked as follows:

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 07 58 PM" src="https://github.com/user-attachments/assets/bdf9886d-829a-4cc4-8930-42b53014d47c" />

* So I clicked on “Begin Installation” and could check the progress:

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 09 27 PM" src="https://github.com/user-attachments/assets/c10e79b8-f6e4-4bf9-904d-092dbac31d15" />

* Finally I can reboot: 

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 42 04 PM" src="https://github.com/user-attachments/assets/84b9012b-05ce-4782-a26d-06d3e97a4031" />

* When the machine is down I clicked on the Power-Off-Button to adjust not to use the ISO-Image after reboot. I.e. moved the USB-drive down in the Boot-order: 

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 44 16 PM" src="https://github.com/user-attachments/assets/87c6c7d4-94d3-4004-8230-f9f475b03fb1" />

* After clicking on “Save” I also adjusted the Network to have a Bridged Network. After that I powered the VM on:

<img width="1758" height="364" alt="image" src="https://github.com/user-attachments/assets/6d834b7c-6d47-422f-b409-d94713357eb6" />

* After rebooting, Screen will appear as shown below,
click on ‘LICENSE INFORMATION’

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 46 23 PM" src="https://github.com/user-attachments/assets/e8c3a253-0740-4466-8a91-9fd2818037c8" />

* Now check on ‘I accept the license agreement’ and click ‘Done’. 

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 46 42 PM" src="https://github.com/user-attachments/assets/f955ad67-c997-4573-ace1-81df67649ed2" />

* Now click on ‘FINISH CONFIGURATION’.

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 48 34 PM" src="https://github.com/user-attachments/assets/93cd52a6-8472-4fc5-bd8c-99a3bcab7543" />

* A couple of secs later the machine is up:

<img width="1440" height="900" alt="Screenshot 2025-09-17 at 8 50 40 PM" src="https://github.com/user-attachments/assets/3d8aa23c-5937-40cf-be99-42e9ff46ceaa" />

### 3. Install Oracle database 19C for ARM

After the complete installation of OEL (Oracle Enterprise Linux) 8.9

Download Oracle 19c software (ARM64 zip) from here (https://drive.google.com/file/d/1tWn3GKdC0VRa46518sfgqOCw4KKiNqgd/view?ts=68c5387e),
or 

Direct download inside VM (Firefox) and Confirm download with `ls -l ~/Downloads/LINUX*`

**Step 1: Download Oracle 19c ARM64 Software Inside the VM**

Oracle 19c ARM64 software was downloaded directly inside the Oracle Linux VM to avoid permission and copy issues.
* **Verify Internet Connectivity**
```
ping google.com
```
* **Download Using Firefox (Inside VM)**

`LINUX.ARM64_1919000_db_home.zip`

* **Confirm Download**
```
ls -l ~/Downloads/LINUX*
```
> -rw-rw-r--. 1 nikita nikita 2415583176 Dec 23 13:38 /home/nikita/Downloads/LINUX.ARM64_1919000_db_home.zip

**Step 2: Switch to Root and Prepare Oracle Directories**

* **Become Root**
```
su -
```
* **Create Oracle Base Directories**
```
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1
```
* **Move the ZIP File to Oracle Home**
```
mv /home/nikita/Downloads/LINUX.ARM64_1919000_db_home.zip \
/u01/app/oracle/product/19.0.0/dbhome_1/
```
* **Set Ownership**
```
chown -R oracle:oinstall /u01
```
**Step 3: Install OS Prerequisites (As Root)**

Oracle recommends installing preinstall packages instead of manual dependency handling.

* **Update System**
```
dnf -y update
```
* **Install Oracle Preinstall Package**
```
dnf -y install oracle-database-preinstall-19c.aarch64
```
> This automatically:
> * Creates oracle user (if not present)
> * Sets kernel parameters
> * Configures limits
> * Installs required RPMs

* **Install GUI & X11 Utilities**
```
dnf -y install xterm tigervnc-server
```
**Step 4: Verify Memory and Swap**
```
free -h
```
> Ensure swap exists (Oracle installer requires swap).

**Step 5: Switch to Oracle User and Configure Environment**
```
su - oracle
```
* **Edit .bash_profile**
```
vi ~/.bash_profile
```
  * Add:
```
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH
```
  * Apply changes:
```
source ~/.bash_profile
```
  * Verify:
```
echo $ORACLE_BASE
echo $ORACLE_HOME
which sqlplus
```

**Step 6: Configure X11 Display**

Oracle installer requires GUI access.

* **From Normal Linux User (nikita)**
```
export DISPLAY=:0
xhost +SI:localuser:oracle
```
> This allows the oracle user to access the X display.

* **Switch Back to Oracle User**
```
su - oracle
export DISPLAY=:0
```
  * Verify DISPLAY:
```
echo $DISPLAY
```

**Step 7: Extract Oracle Software**
```
cd $ORACLE_HOME
unzip LINUX.ARM64_1919000_db_home.zip
```
* **Additional Steps**

  * Edit the SELinux config file:
```
vi /etc/selinux/config
```
  * Change:
```
SELINUX=enforcing
```
  * to:
```
SELINUX=permissive
```
`:wq`

  * **Stop firewall immediately**
```
systemctl stop firewalld
```
  * **Disable firewall permanently**
```
systemctl disable firewalld
```

**Step 8: Run Oracle Installer**
```
cd $ORACLE_HOME
./runInstaller
```
> The Oracle Universal Installer (OUI) launches successfully.

**Step 9: Installer Selections (GUI)**

During the installation wizard:
  * Select on: ‘Setup software only’. Click Next
  * Select “Single instance database installation” option and click Next.
  * Select ‘Enterprise Edition’ & Click on Next.
  * Click on Next.
  * Click on Next again.
  * Click on Next again.
  * Check ‘Automatically run configuration scripts’ and provide the password for ‘root’ user .Click Next.
  * Check IGNORE ALL & Click on Next.
  * Click on ‘Yes’
  * Click INSTALL.
  * Now the following screen will appear & it will take time to install the software.

<img width="589" height="451" alt="Screenshot 2025-12-23 at 5 17 48 PM" src="https://github.com/user-attachments/assets/47326047-c354-4921-a451-889eb93d01f3" />

  * Click on ‘Yes’. 

<img width="588" height="407" alt="Screenshot 2025-12-23 at 5 18 30 PM" src="https://github.com/user-attachments/assets/67dde50e-e590-49be-aa1d-596a4af31714" />

  * Now select ‘CLOSE’. 

**Step 10: Execute Root Scripts**
When prompted by the installer:

* **Open a New Terminal as Root**
```
su -
```
* **Run the scripts exactly as shown by the installer, for example:**
```
/u01/app/oraInventory/orainstRoot.sh
/u01/app/oracle/product/19.0.0/dbhome_1/root.sh
```
> Wait for successful completion.

**Step 11: Finish Installation**

> After root scripts complete, return to installer window and click Finish.

* **Installation Verification**
```
su - oracle
sqlplus -v
```
* **output:**
```
SQL*Plus: Release 19.0.0.0.0 - Production
```
> Oracle 19c software installation is now complete.

### 4. Create an Oracle Database

1. Login as oracle
```
whoami
```
2. Environment must be correct
```
echo $ORACLE_BASE
echo $ORACLE_HOME
which sqlplus
```
> Expected:
> * ORACLE_BASE → /u01/app/oracle
> * ORACLE_HOME → /u01/app/oracle/product/19.0.0/dbhome_1
> * sqlplus path → inside $ORACLE_HOME/bin

3. Start DBCA
```
dbca
```
> GUI should open.

4. Select Create Database Option, and click Next.
5. Select Advanced Configuration Option, and click Next.
6. Continue with Next Option
7. Select and type your Global Database name and SID: mine was ORCL, and uncheck container DB.
8. On storage option, check second option then click on next.
9. Enable FRA & Archive log Destination by checking dialogue Box
10. If we want to create listener then feed entry else Ignore.
11. Skip the vault option.
12. Check the sample schema option
13. We can skip management options so click next.
14. Specify DB Superuser Credential
15. Click on yes and proceed
16. Click on Create Database Option and continue and then Finish and now close. 

17. After DBCA Success:

  a. Verify database status
```
. oraenv
ORACLE_SID=orcl
sqlplus / as sysdba
```
```
select name, open_mode from v$database;
```
  b. Check ARCHIVELOG mode
```
archive log list;
```
  c. Check datafiles
```
select name from v$datafile;
```
