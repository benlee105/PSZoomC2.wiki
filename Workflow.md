
## Step 0: Choose your flavour
PowerShell, Bash or C#?  
  
Pick your flavour in https://github.com/benlee105/PSZoomC2/releases

## Step 1: Sign up for Zoom Account
Sign up for a Zoom account on https://marketplace.zoom.us/

## Step 2: Build a Zoom App

| Description | Screenshot |
| ------- | :------: |
| Login to https://marketplace.zoom.us/ > mouse over Develop > Build App   | <img width="131" height="90" alt="image" src="https://github.com/user-attachments/assets/a9c89b56-5b75-4192-bd7c-b1268d030c9e" />   |
| Choose Server to Server OAuth app then fill in an App Name of your choice  | <img width="567" height="134" alt="image" src="https://github.com/user-attachments/assets/e1aa5b3a-4bf7-491b-8d7c-a8530b3e6603" />  |


## Step 3: Fill in App Information

| Description | Screenshot |
| ------- | :------: |
| Click Information and fill in Short Description, Company Name & Developer Contact Information | <img width="1006" height="723" alt="image" src="https://github.com/user-attachments/assets/107d266e-21fb-4b85-ad99-4e0db4264d0e" /> |

## Step 4: Set App API Permissions then publish app
**Note: This section needs to be improved to select only relevant permissions**  
  
| Description | Screenshot |
| ------- | :------: |
| Click Scopes, tick all permissions under Team Chat then click Done   | <img width="221" height="251" alt="image" src="https://github.com/user-attachments/assets/d113f19c-fd14-4de1-805a-5141cf19a570" /> |
| Click Activation, then publish the app.  | <img width="821" height="244" alt="image" src="https://github.com/user-attachments/assets/27672b94-4193-4799-8b28-df4469e50309" /> |


## Step 5: Get App Creds & Add into script/code

| Description | Screenshot |
| ------- | :------: |
| Click App Credentials, copy the Account ID, Client ID and Client Secret.  | <img width="990" height="430" alt="image" src="https://github.com/user-attachments/assets/f7a5425d-4e8a-4610-a029-9abde16ec620" /> |
| Fill in the credentials to the script/code! **For C#, add creds into Program.cs** | <img width="449" height="489" alt="image" src="https://github.com/user-attachments/assets/026c6831-9877-48b3-a56e-e48b29ea27d0" /> |


## Step 6: Create channel in Zoom Workplace

| Description | Screenshot |
| ------- | :------: |
| Launch Zoom Workplace > click Team Chat > create ... beside Channels > click Create channel | <img width="362" height="127" alt="image" src="https://github.com/user-attachments/assets/bc9f815f-fb2e-4c8c-bf48-45882570379a" /> |


## Step 7: Fill in Channel Name

| Description | Screenshot |
| ------- | :------: |
| Fill in the channel name to your script/code! **For C#, fill channel name into Program.cs** | <img width="449" height="489" alt="image" src="https://github.com/user-attachments/assets/49004fcc-1402-4a39-9336-f3ff2f8d8f8a" /> |

## Step 8: Run!

| Code Type | Instructions |
| ------- | :------: |
| C#  | Compile or Build the code in Visual Studio! |
| PowerShell | Run the script either via powershell.exe or powershell_ise.exe |
| Bash | chmod +x ZoomSeeTwo.sh && .ZoomSeeTwo.sh |