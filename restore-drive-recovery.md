To create a recovery drive in PowerShell and use an ISO file, you can use the following steps:

Insert a USB drive into your computer that is at least 16GB in size.
Open PowerShell with administrator privileges.
Run the following command to create the recovery drive:
mathematica

New-Item -ItemType Directory -Path "X:\RecoveryImage"
Replace "X" with the drive letter of your USB drive.
Mount the ISO file by running the following command:
swift

Mount-DiskImage -ImagePath "C:\Path\to\ISO\file.iso"
Replace "C:\Path\to\ISO\file.iso" with the path to your ISO file.
Run the following command to copy the recovery files to the USB drive:
mathematica

Copy-Item -Recurse D:\ C:\RecoveryImage\
Replace "D" with the drive letter of the mounted ISO file, and "C:\RecoveryImage" with the path to the "RecoveryImage" directory created in step 3.
Unmount the ISO file by running the following command:
swift

Dismount-DiskImage -ImagePath "C:\Path\to\ISO\file.iso"
Replace "C:\Path\to\ISO\file.iso" with the path to your ISO file.
Run the following command to create the recovery drive:
vbnet

Invoke-WmiMethod -Namespace root\default -Class Win32_OperatingSystem -Name CreateRecoveryDrive -ArgumentList "X:\", $false, "C:\RecoveryImage\install.wim", "Windows Recovery Environment", $false, $false
Replace "X" with the drive letter of your USB drive, and "C:\RecoveryImage\install.wim" with the path to the "install.wim" file in the "RecoveryImage" directory.