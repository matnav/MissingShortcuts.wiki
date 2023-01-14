# Fix-MissingShortcuts.ps1

This script is designed to replace missing shortcuts on a Windows system using a template file containing the shortcut files. The script is authored by Matthew Navarette and was created on January 14, 2023.

## How to Use
To use this script, you will need to provide a CSV file containing the following information for each shortcut:

* ShortcutFull
* ShortcutName
* ShortcutPath
* Target
* WorkingDirectory
An example of the format for the CSV file is provided below:

|ShortcutFull                                                                             |ShortcutName          |ShortcutPath                                                      |Target                              |WorkingDirectory                 |
|-----------------------------------------------------------------------------------------|----------------------|------------------------------------------------------------------|------------------------------------|---------------------------------|
|C:\ProgramData\Microsoft\Windows\Start Menu\Programs\7-Zip\7-Zip File Manager.lnk        |7-Zip File Manager.lnk|C:\ProgramData\Microsoft\Windows\Start Menu\Programs\7-Zip        |C:\Program Files\7-Zip\7zFM.exe     |                          |
|C:\ProgramData\Microsoft\Windows\Start Menu\Programs\7-Zip\7-Zip Help.lnk                |7-Zip Help.lnk        |C:\ProgramData\Microsoft\Windows\Start Menu\Programs\7-Zip        |C:\Program Files\7-Zip\7-zip.chm    |                                 |
|C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Accessibility\Speech Recognition.lnk|Speech Recognition.lnk|C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Accessibility|C:\WINDOWS\Speech\Common\sapisvr.exe|%windir%\system32\Speech\SpeechUX|




The script imports the CSV file containing the shortcut information using the Invoke-WebRequest cmdlet and Import-Csv cmdlet. To ensure the script runs correctly, please ensure that the file path specified in the script matches the location where you have saved the CSV file.

The script then checks the existence of the target paths for the shortcuts and creates a shortcut on the Public Desktop using the WScript.Shell COM object. If the target path exists, the script will then check if the shortcut itself exists. If the shortcut is missing, it will create it and keep track of the number of missing shortcuts.

Please note that the script is currently set to look for the CSV file in the location C:\matnav\shortcuts.csv. If the location of your file differs, please make sure to adjust the file path in the script accordingly.

In case you encounter any issues while running the script, you can check the error message displayed in the PowerShell console. If the issue persists, you may need to troubleshoot your system or reach out to someone with more experience for further assistance.