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

## Table of Contents

- [FileNotFoundError](#filenotfounderror-)
- [FileExistsError](#fileexistserror-)
- [FileNameNotGivenError](#filenamenotgivenerror-)
- [DirectoryNotFoundError](#directorynotfounderror-)
- [CompilationError](#compilationerror-)
- [ArgumentNotPassError](#argumentnotpasserror-)
- [InvalidArgumentError](#invalidargumenterror-)

## FileNotFoundError [🔝](#table-of-contents)

_How error looks:_
```
------------------------------------
Compilation Doesn't Starts ....
FileNotFoundError: File 'file_name.c' not exists ..
------------------------------------
```

_About the error: This error occurs when your pass a file name which doesn't exists in you system._

## FileExistsError [🔝](#table-of-contents)

_How error looks:_
```
------------------------------------
FileExistsError: File '{file_name}.c' already exists ...
------------------------------------
```

_About the error: This error occurs when your pass a file name which already exists in you system._

## FileNameNotGivenError [🔝](#table-of-contents)

_How error looks:_
```
------------------------------------
Compilation Doesn't Starts ....
FileNameNotGivenError: C file name not given ....
------------------------------------
```

_About the error: This error occurs when you don’t pass the file name of c file._

## DirectoryNotFoundError [🔝](#table-of-contents)

_How error looks:_
```
------------------------------------
Compilation Doesn't Starts ....
DirectoryNotFoundError: Directory 'file_name.c' not exists ...
------------------------------------
```

_About the error: This error occurs when you pass a directory location which does not exists in your system._

## NotADirectoryError [🔝](#table-of-contents)

_How error looks:_
```
------------------------------------
Compilation Doesn't Starts ....
NotADirectoryError: Given path 'C:\\dirs\\path\\file_name.c' is not a path of directory ...
------------------------------------
```

_About the error: This error occurs when you pass directory name with file name, because of this utility can't able to find directory._

## CompilationError [🔝](#table-of-contents)

_How error looks:_
```
CompilationError: There is error in compilation of file_name.c
```

_About the error: This error occurs when there is an error in the compilation process._

## ArgumentNotPassError [🔝](#table-of-contents)

_How error looks:_
```
---------------------------------------------------------
ArgumentNotPassError: You doesn't pass any argument .....
---------------------------------------------------------
```

_About the error: This error occurs when you doesn't passes any argument to the utility._

## InvalidArgumentError [🔝](#table-of-contents)

_How error looks:_
```
------------------------------------------------------------------
InvalidArgumentError: Given value to argument is invalid .........
------------------------------------------------------------------
```
