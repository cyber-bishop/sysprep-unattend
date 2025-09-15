# Sysprep with unattend.xml file to skip OOBE

## Context and Details

Sysprep removes computer specific information such as the computer's security identifier (SID). Which is useful to avoid errors with identical SIDs when joining Active Directory Domains.

Sysprep usually requires some troubleshooting, the following logs were indispensible during this project:

```
C:\Windows\System32\Sysprep\Panther\setupact.log
C:\Windows\System32\Sysprep\Panther\setuperr.log
```

During testing on Windows 11, the logs revealed that the application "Microsoft.OneDriveSync" prevented Sysprep from running successfully. To proceed, you must uninstall the application for all users. The following command can be used:

```
Get-AppxPackage -AllUsers | Where-Object -Property Name -Like *onedrive* | Remove-AppPackage -AllUsers
```

The unattend.xml file within the repository references [Microsoft Documentation on Automate OOBE](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/automate-oobe). One of the main additions is the AutoLogon portion, where an account needs to be specified to get through OOBE without interacting with any menus.

```
            <AutoLogon>
                <Password>
                    <Value>password</Value>
                    <PlainText>true</PlainText>
                </Password>
                <Enabled>true</Enabled>
                <Username>username</Username>
            </AutoLogon>
```

## Sysprep command

The following command will Sysprep the machine, reboot into OOBE mode, and use the unattend file get through OOBE mode.

```
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /reboot /unattend:'C:\Path\To\unattend.xml'
```
