Windows:

```dos
# cmd with admin authority
cd C:\Windows\System32\config\systemprofile
mklink /D .ssh "C:\Users\fa fa\.ssh"
cd AppData\Local
mklink /D nvim "C:\Users\fa fa\AppData\Local\nvim"
mklink /D nvim-data "C:\Users\fa fa\AppData\Local\nvim-data"
mklink /D coc "C:\Users\fa fa\AppData\Local\coc"

# Add your dependencies path (e.g, `C:\Users\fa fa\.bin`) into system environment variable.
```