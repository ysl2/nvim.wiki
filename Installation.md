## Windows

1. Install `powershell 7` via microsoft store

   ```
   # Add path below to $PATH, and keep it in front of the original powershell to replace the original powershell.
   C:\Program Files\WindowsApps\Microsoft.PowerShell_7.3.2.0_x64__8wekyb3d8bbwe
   ```

2. Install necessary visual studio clang dependencies:

   ![image](https://user-images.githubusercontent.com/39717545/216550486-9b4b9b11-3342-4f65-9ed8-9724106e19e4.png)

2. Install dependencies via choco:

   ```
   choco install git python nodejs yarn fzf ripgrep cmake llvm

   # Add cmake to $PATH
   C:\Program Files\CMake\bin

   pip install pynvim
   ```