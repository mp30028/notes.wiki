1. List existing symlinks with Powershell <br/>
`Get-ChildItem -Path "G:" -Force | Where-Object { $_.LinkType -ne $null -or $_.Attributes -match "ReparsePoint" } | ft FullName,Length,Attributes,Linktype,Target`

2. To create a symlink <br/>
`New-Item -ItemType Junction -Path "G:\my\new\link" -Target "G:\path\to\my\folder"`

3. To remove a symlink <br/>
This removes the link but does not delete the contents of the linked directory. <br/>
Using `delete` or `rm` will delete the contents. Need to be careful. <br/>
`(Get-Item G:\my\new\link).Delete()`

3.[All about creating symlinks in Powershell](https://winaero.com/create-symbolic-link-windows-10-powershell/)
