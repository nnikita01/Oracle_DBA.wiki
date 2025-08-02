1. Find your current path.

<img width="908" height="619" alt="Screenshot 2025-07-27 at 4 16 42 PM" src="https://github.com/user-attachments/assets/88929062-35f7-477e-b160-76c6e1cb4da2" />

2. By entering one command change your path to “/”

<img width="908" height="342" alt="Screenshot 2025-07-27 at 4 18 56 PM" src="https://github.com/user-attachments/assets/a71cc681-ee56-4ace-988c-bf95b5d2a974" />

3. Again change your path to “/home/ec2-user”

<img width="908" height="342" alt="Screenshot 2025-07-27 at 4 21 08 PM" src="https://github.com/user-attachments/assets/ac4530e6-98c8-41ef-a1f0-54db954a9867" />

4. Create a directory with your first name.

> * `mkdir nikita` - to create a directory named **nikita**, and press `ls` - to check if its created or not. 

<img width="1183" height="342" alt="Screenshot 2025-07-27 at 4 23 11 PM" src="https://github.com/user-attachments/assets/aa3a2724-4d75-4532-b5f6-70b4f636f543" />

5. Create a directory along with sub directory (Parent Directory: {your last name} sub directory: {sha} ).

> * `mkdir -p singh/sha` - to create a parent directory named **singh** along with sub directory named **sha** , and press `ls singh` - to check if its created or not

<img width="1183" height="92" alt="Screenshot 2025-07-27 at 4 32 02 PM" src="https://github.com/user-attachments/assets/9e287771-77b2-4edd-bbf6-a5fceda41387" />

6. Long list all directory and files with hidden directory & files.

> * `ls -al` 

<img width="1183" height="817" alt="Screenshot 2025-07-27 at 4 35 57 PM" src="https://github.com/user-attachments/assets/69e44b9d-9eec-4bf8-95be-2998258be834" />
<img width="1183" height="873" alt="Screenshot 2025-07-27 at 4 36 47 PM" src="https://github.com/user-attachments/assets/27ecadd4-0557-4354-97bf-1c84501b2de3" />

7. Long list in reverse order. 

> * `ls -rtl`

<img width="862" height="561" alt="Screenshot 2025-07-27 at 4 43 15 PM" src="https://github.com/user-attachments/assets/46a5f5a2-a441-4b16-99dd-8204b1ac1033" />

8. Redirect long list of / mount point to your {first name} directory which you had created with a file name {mylist} .

> * First just to see the output of / mount point directory: `ls -l /` ,and 
> * after you saw what's inside you root directory you want to redirect that output into your **first name** directory with a file name **mylist**: 

> * `ls -l / > /home/ec2-user/nikita/mylist` 
> * to see the contents of that file press `cat /home/ec2-user/nikita/mylist` 

<img width="862" height="552" alt="Screenshot 2025-07-27 at 5 03 44 PM" src="https://github.com/user-attachments/assets/cc8b4e6c-0b22-499f-81d5-092eb28909de" />
<img width="862" height="607" alt="Screenshot 2025-07-27 at 5 04 33 PM" src="https://github.com/user-attachments/assets/9474a760-6b86-4522-8dc5-48743432213c" />

9. Copy {mylist} to {mynewlist}

> * `cp nikita/mylist /home/ec2-user/nikita/mynewlist` 

<img width="862" height="213" alt="Screenshot 2025-07-27 at 5 47 21 PM" src="https://github.com/user-attachments/assets/93da273e-010f-448e-a49a-288e452f86e8" />

10.  Rename {mylist} to {mylist.old}

> * `mv mylist mylist.old`

<img width="862" height="283" alt="Screenshot 2025-07-27 at 5 54 29 PM" src="https://github.com/user-attachments/assets/caae4f90-12be-46c8-bbdd-a873d90bc67d" />

11.  Create a new directory with your last name and a sub directory {your location} under ec2-user
directory (Using single command)

> * `mkdir -p /home/ec2-user/singh/bengal` 

<img width="862" height="852" alt="Screenshot 2025-07-27 at 6 09 35 PM" src="https://github.com/user-attachments/assets/646ebf12-29e0-43e9-9b7f-5b43b49092fb" />

12. Copy {first name} directory to {last name}/{your location} directory. 

> * `cp -r nikita/ singh/bengal/` ,and to check: `ls -l singh/bengal`

<img width="862" height="246" alt="Screenshot 2025-07-27 at 6 16 47 PM" src="https://github.com/user-attachments/assets/b1daf8a8-f7ec-4ad7-9c8b-7e084b138aa9" />

13. Delete {first name} directory from ec2-user directory.

> * `rm -r nikita` , and to check: `ls -l`

<img width="862" height="549" alt="Screenshot 2025-07-27 at 6 20 47 PM" src="https://github.com/user-attachments/assets/2e59e9fc-fef8-4d44-9254-719a15613b8b" />

14. Redirect the output of calendar 2025 to {mynewlist} keeping all previous contain of the file {mynewlist}

> * `cal 2025 >> mynewlist` and to check: `cal mynewlist`

<img width="862" height="741" alt="Screenshot 2025-07-27 at 6 32 54 PM" src="https://github.com/user-attachments/assets/3bf95b5a-88d7-4419-a8aa-ad90c041e69e" />

15. Rename {your location} directory to {your first name}

> * `mv singh/bengal /home/ec2-user/singh/nikita`

<img width="862" height="135" alt="Screenshot 2025-07-27 at 6 51 59 PM" src="https://github.com/user-attachments/assets/a5103f08-1325-4b43-af70-11ac5a9353d5" />

16. Move {your first name} directory to ec2-user directory

> * `mv singh/nikita /home/ec2-user/` ,and to check `ls -rtl` 

<img width="862" height="624" alt="Screenshot 2025-07-27 at 7 00 35 PM" src="https://github.com/user-attachments/assets/14da06c9-4cf8-4077-9ba7-d48ee628485d" />

17. Create a file {my commands} inside {last name} directory and type all the commands that you had learned till date. 

> * I have already created a directory with my lastname `singh` i will change the pwd to singh directory by: `cd singh`
> * then i will create a new file named `mycommands` and type all the commands i've learned so far by: `cat > mycommands.txt`
> * and to check the file content: `cat mycommands.txt`

<img width="685" height="590" alt="Screenshot 2025-08-02 at 9 26 12 PM" src="https://github.com/user-attachments/assets/ae4c884e-d119-4004-b2c2-099cd31a997e" />

<img width="685" height="532" alt="Screenshot 2025-08-02 at 9 26 44 PM" src="https://github.com/user-attachments/assets/e6161d2a-a5e5-4cdf-8728-1390fc0d484d" />

18. Append current date to the above file. 

> * `date >> mycommands.txt`

<img width="685" height="568" alt="Screenshot 2025-08-02 at 9 29 31 PM" src="https://github.com/user-attachments/assets/a420d6ae-9121-49ea-8a01-337d865be3e0" />


19. Create a 0byte sized file inside {last name} directory. 

> * `touch singh/n001`

<img width="862" height="131" alt="Screenshot 2025-07-27 at 7 08 23 PM" src="https://github.com/user-attachments/assets/386b23ca-855d-4b6f-a584-9e1d679a3279" />

20. Move {last name} directory into your {first name} directory inside ec2-user.

> * `mv singh/ /home/ec2-user/nikita/`

<img width="862" height="606" alt="Screenshot 2025-07-27 at 7 13 24 PM" src="https://github.com/user-attachments/assets/f524b83a-8503-45b5-bb20-a3e29b161c12" />
