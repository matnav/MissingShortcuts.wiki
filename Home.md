Fix-MissingShortcuts.ps1
This script is designed to replace missing shortcuts on a Windows system using a template file containing the shortcut files. The script is authored by Matthew Navarette and was created on January 14, 2023.

How to Use
To use this script, you will need to provide a CSV file containing the following information for each shortcut:

- ShortcutFull
- ShortcutName
- ShortcutPath
- Target
- WorkingDirectory
An example of the format for the CSV file is provided below:

`ShortcutFull,ShortcutName,ShortcutPath,Target,WorkingDirectory
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\7-Zip\7-Zip File Manager.lnk,7-Zip File Manager.lnk,C:\ProgramData\Microsoft\Windows\Start Menu\Programs\7-Zip,C:\Program Files\7-Zip\7zFM.exe,`

The script imports this CSV file using the Invoke-WebRequest cmdlet and Import-Csv cmdlet. You will need to change the file path in the script to the location where you have saved the CSV file.

The script then checks if the target path of the shortcuts exist and creates a shortcut on the Public Desktop using the WScript.Shell COM object.
It then checks if the target path exist, if true then check if the shortcut exist, if the shortcut doesn't exist, create it and keep count of missing shortcuts.

Please note that the Test-Path method doesn't work correctly with hidden files, so this is a quick workaround.

At the end of the script, if no missing shortcuts were found, it will display a message saying that no missing shortcuts were found.

Please note that the script is set to look for the file in the location C:\matnav\shortcuts.csv , you may need to change that location to match your file location.

Also the the script is set to save the shortcut on the Public Desktop, you may need to change that location to match your preference.

If you encounter any issues while running the script, you can check the error message displayed in the PowerShell console. If you continue to experience issues, you may need to troubleshoot your system or reach out to the script's author for support.