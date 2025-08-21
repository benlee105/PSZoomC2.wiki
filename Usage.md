## Step 1: Run!

| Code Type | Instructions |
| ------- | :------: |
| C#  | Compile or Build the code in Visual Studio! |
| PowerShell | Run the script either via powershell.exe or powershell_ise.exe |
| Bash | chmod +x ZoomSeeTwo.sh && .ZoomSeeTwo.sh |

## Step 2: Execute Commands via Zoom Workplace Chat
Type in commands in Zoom Workplace channel chat, to remotely execute commands on listener using the syntax:  
`command: <shell command>`  
  
For example:  
`command: hostname`  
`command: whoami`
  
| App | Screenshot |
| --- | :---: |
| What it looks like in Zoom Workspace | <img width="480" height="237" alt="image" src="https://github.com/user-attachments/assets/12c79c65-fd8b-4979-aa13-2ae80d83ad2b" /> |
| What it looks like in terminal | <img width="625" height="119" alt="image" src="https://github.com/user-attachments/assets/4cf09a77-a65a-4106-988c-858cb2fa5f04" /> |




## Step 3: Get output from Zoom Workspace
Look at Zoom Workspace for output of command.

| App | Screenshot |
| --- | :---: |
| What it looks like in Zoom Workspace | <img width="501" height="298" alt="image" src="https://github.com/user-attachments/assets/3ad73453-dcd6-4fa1-9b3f-933b4669b2e9" /> |

## Step 4: Decode output
Use [Cyberchef](https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true,false)) to base64 decode the output from Zoom Workspace.  
  
Or use PowerShell command to decode:  
`[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String('base_64_content_here'))`  

<img width="854" height="38" alt="image" src="https://github.com/user-attachments/assets/d901b205-a474-4fd8-a22d-4c5525e6f4f6" />
