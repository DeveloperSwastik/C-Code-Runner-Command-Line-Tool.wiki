<p align="center">
  <img alt="Logo Image" src="https://raw.githubusercontent.com/DeveloperSwastik/C-Code-Runner-Command-Line-Tool/main/Images/C%20Code%20Runner%20Logo.png">
</p>

***

<p align="center">
<a href="https://github.com/DeveloperSwastik/C-Code-Runner-Command-Line-Tool/wiki">
  <img alt="Home" src="https://cdn-icons-png.flaticon.com/128/1946/1946436.png" width='55px'>
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DeveloperSwastik/C-Code-Runner-Command-Line-Tool/wiki/Downloads">
  <img alt="downloads" src="https://cdn-icons-png.flaticon.com/128/724/724933.png" width='55px'>
</a>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://github.com/DeveloperSwastik/C-Code-Runner-Command-Line-Tool/wiki/Documentations">
  <img alt="Documentations" src="https://cdn-icons-png.flaticon.com/128/2991/2991106.png" width='55px'>
</a>
</p>

***


> _Download C Code Runner Version 2.0 [Download Version 2.0 Latest Patch Release](https://drive.google.com/uc?id=1ukwh7R9NbgUwpbIJDfI5-ZQyNiMxcyC0&export=download)_

## Table of Contents

- [How to Setup C Code Runner Version 2.0 On Your Windows Machine](#how-to-setup-c-code-runner-version)
  - [Method 1 {Recommended Method}](#method-1)
  - [Method 2](#method-2)
- [Arguments Pass to C Code Runner](#arguments-pass-to-c-code-runner-)
- [All C Code Runner Commands ](#all-c-code-runner-commands-)

<a name="how-to-setup-c-code-runner-version"></a>
## How to Setup C Code Runner Version 2.0 On Your Windows Machine [🔝](#table-of-contents)

<a name="method-1"></a>
### Method 1 {Recommended Method}: [🔝](#table-of-contents)

_Step 1: Download **C_Code_Runner.zip** file by clicking below download link._

<a href="https://drive.google.com/uc?id=1ukwh7R9NbgUwpbIJDfI5-ZQyNiMxcyC0&export=download">_Download Version 2.0 Latest Patch Release_</a>

_Step 2: Extract the **c_code_runner.zip** file for getting **c_code_runner.exe** file_

_Step 3: Reach the file location in CMD where **c_code_runner.exe** file is extracted._

_Step 4: Run the below command in CMD._

```
c_code_runner.exe --run
```

_Step 5: After process complete you can delete both the downloaded .zip and extracted .exe file form your system_

_Step 6: Now you have to add **"C:\C Code Runner"** path to user environment variable._

> How to add path to Environment Variable:

- _Step 1: Press **windows + r** key to open Run Command Window._
- _Step 2: Type command **system.cpl** and press ok. This open **System properties panel**._
- _Step 3: Click on **Advance** option at the top._
- _Step 4: Click on **Environment Variables...** option at the top._
- _Step 5: In user variable double click on **PATH**._
- _Step 6: Click on **New** option at the top right._
- _Step 7: Paste the path in new entry box._
- _Step 8: Then press ok._
- _Step 9: Then again press ok._
- _Step 10: Then again press ok._
- _Now your path is added to environment variable._

_Step 7: Verify installation, reopen CMD and run command given below._

```
c_code_runner --about
```

> _If it show the output similar to given below. Then congratulations **c_code_runner** utility is successfully installed in your machine._

<p align="center">
  <img alt="Output Image" src="https://drive.google.com/uc?export=view&id=17uXvfnr8d_OFkJr6cPCRkyk28eWTtGuB">
</p>

> _Note 1: If you are using any code editor having its own terminal like VScode then you have to restart the software to refresh it's terminal._

> _If you got error the please use [C Code Runner Debugger](https://github.com/DeveloperSwastik/C-Code-Runner-Command-Line-Tool/wiki/C-Code-Runner-Debugger-Version-1.0-Documentation) or try second method._

<a name="method-2"></a>
### Method 2 : [🔝](#table-of-contents)

_Step 1: Download **C_Code_Runner.zip** file by clicking below download link._

<a href="https://drive.google.com/uc?id=1ukwh7R9NbgUwpbIJDfI5-ZQyNiMxcyC0&export=download">_Download Version 2.0 Latest Patch Release_</a>

_Step 2: Extract the **c_code_runner.zip** file for getting **c_code_runner.exe** file_

_Step 3: Copy and paste the extracte **c_code_runner** file in the directory where you are currently working and now you can use the features of **C Code Runner** without any setup._

## Arguments Pass to C Code Runner [🔝](#table-of-contents)

|Arguments                                 |Input                                                                                                          |Working                                                    |
|------------------------------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
|_--h, --help_                             |_Take no input_                                                                                                |_Show Help Message_                                        |
|_--f, --file_                             |_Take file name of .c {input} file_                                                                            |_Compile file to .exe_                                     |
|_--d, --dir                               |_take the directory path where input {.c} file store. If file is not store in current directory_               |_Locate file to the path provided_                         |
|_--o, --output_                           |_Take file name of .exe {output} file_                                                                         |_Use file name instead of default{file name of input file}_|
|_--@, --abp, --addBoilerPlate_            |_Take file name of .c file_                                                                                    |_Add basic boiler plate to c file_                         |
|_--!, --mkfwbp, --makeFileWithBoilerPlate_|_Take file name of .c file_                                                                                    |_Create C file with basic boiler plate_                    |
|_--?, --cfu, --checkForUpdate_            |_Take no input_                                                                                                |_Check whether any update present or not_                  |
|_--about_                                 |_Take 'About' or 'about' as value_                                                                             |_Display the basic documentation of utility_               |
|_--run_                                   |_Take 'Start_process' or 'start_process' as value_                                                             |_Start the setup process of C Code Runner_                 |
|_--version_                               |_Take no input_                                                                                                |_Show the current version of software_                     |

## All C Code Runner Commands [🔝](#table-of-contents)

- _If you want to see help message. Use command given below and press enter._

```
c_code_runner --h
```

- _For compile and execute c code. Use command given below and then and press enter._

```
c_code_runner --f input_file_name.c
```

- _For compile file with specific name by default it is of the same name of input file with .exe extension and then execute it. Use command given below and press enter._

```
c_code_runner --f input_file_name.c --o output_file_name.exe
```

- _If you want to create c file with basic boiler plate. Use the command given below and press enter._

```
c_code_runner --! file_name.c or c_code_runner --! path\file_name.c
```

- _If you want to add with basic boiler plate to c file. Use the command given below and press enter._

```
c_code_runner --@ file_name.c or c_code_runner --@ path\file_name.c
```

- _If you want to check whether any update for **C Code Runner** present or not. Use the command given below and press enter._

```
c_code_runner --?
```

- _For starting the setup process. Use the command given below and press enter._

```
c_code_runner --run
```

- _If you want to get details about C Code Runner. Use command given below and press enter._

```
c_code_runner --about
```

- _If you want to know the currently installed version of C Code Runner. Use the command given below and press enter._

```
c_code_runner --version
```

> _Note 2: Above commands work in case of first method of setup._

> _Note 3: If you are following method 2 then you have to just give relative path of **c_code_runner.exe** file to execute command if you copy paste the file in current working directory or else give absolute path to the **c_code_runner.exe** file to take use of it._

```
.\c_code_runner.exe --arguments
```
or
```
%path%\c_code_runner.exe --arguments
```