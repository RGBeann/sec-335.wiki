1. with browser protection it is impossible to download the winpeas file therefore we copied it into a .txt doc in the downloads folder and saved it as a .ps1 to make it a script. 

move to your downloads file

2. to bypass the current user in the execution policy run
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope CurrentUser

3. Disable windows defender and run: ./winpeas.ps1 > ./output.txt
this will take a while and will leave an output.txt file in the same dir as your winpeas.ps1 file 

Output will look something like this 
<img width="466" height="322" alt="image" src="https://github.com/user-attachments/assets/1c93232a-4894-46fd-bc24-d7aa8ecd652b" />


4. 

screenshot of second winpeas 
<img width="515" height="356" alt="image" src="https://github.com/user-attachments/assets/59eda1f6-c182-44a4-85ac-ee9fc7a0d014" />


