# Python Installation Guide
This is the Python installation procedure for educational Robomation robot coding. <br>
The guide is based on **Windows 11** and the **Chrome** browser.

If you haven't downloaded and installed Visual Studio Code and Python tools yet, here is how to get started. <br>
Note: Menus may differ slightly depending on the software version.

### Version<br>
> OS: Windows 11 <br>
> Browser: Chrome <br>
> Python: **python-3.9.13** <br>


<br><br>
If this is your first time installing Python, please click [How to Install Python](#1-python-installation).

<br><br><br>
### Table of Contents
 [What is Python?](#what-is-python) <br>
 [Python Installation](#1-python-installation) <br>
 [Visual Studio Code Installation](#2-visual-studio-code-installation) <br>
 

<br><br><br>
## What is Python?
Python is a programming language that is easy for beginners to learn. Once you understand how to create computer programs with Python, you can easily create programs in other programming languages as well. <br><br>
In the past, programs were made by entering binary numbers (0s and 1s). This code made of binary numbers is called **Binary Code**. However, making programs with binary numbers is too difficult and inefficient for humans, so **Programming Languages** were created to be easier for people to understand. Programs written in these languages are called **Source Code**.<br>

![image-79](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/1c93a87c-630d-4460-8911-fce3d54b1927)




<br><br>
So, which programming language should we learn? Which one is the best? Many languages exist in the world, but there is no absolute superior language. <br>
However, since Python is easy for beginners, understanding the logic of making programs with Python makes it easier to transition to other languages later.<br>
![image-80](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/9028a8d4-905c-486a-b809-e3e4f06a7786)

<br><br>
### Why Python is Popular
Python is an easy language for beginners. What are the reasons?

**First, it is easy for non-majors to learn.**

The syntax is simple. Languages like C have complex grammar that even Computer Science students feel difficult. Python, however, has a very straightforward syntax.

**Second, it can be used in various fields.**

Because many people use it, it is versatile. It can be used for everything from basic desktop applications to web servers, hacking tools, IoT, and Artificial Intelligence.

**Third, it works identically on most operating systems.**

You can use it the same way across most operating systems(OS) environments. Many programming languages are limited to specific operating systems or behave differently depending on the platform. Python, however, offers a consistent experience across all OS.

However, there are downsides.<br>

**It is slow.**<br>

Python is generally about 10 to 350 times slower than the C language. C is difficult but fast. Therefore, massive games are usually built using C or C++, but since modern computer performance is so high, you won't notice the speed difference unless you are running programs that require heavy computations.




<br><br><br>


## 1. Python Installation

___


<details>

**<summary>How to Downgrade Python to a Specific Version</summary>**

### Downgrading to the Correct Python Version
If you have already installed Python but the version is 3.11 or higher, you must uninstall it and reinstall a compatible version to use Robomation products smoothly.

#### Uninstall
Open File Explorer, find the high-version Python installer executable (e.g., 'python-3.**') in your Downloads folder, and run it.
![image-15](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/2c94e960-813a-4365-b467-a6208ecb02c3)



Click Uninstall to complete the removal.<br>
After uninstallation, restart your computer.  

![image-7](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/ec76d4a8-103b-4a5d-a006-80da757382bf)


Once removed, visit the Python website at https://www.python.org/  
and install **python-3.9.13** as described in the [**<ins>How to Install Python</ins>**](#1-python-installation) section. <br> <br><br>
Press (Windows) + R, type `cmd` to open the command prompt, and type `python --version` to check the version.

For macOS, type `python3 --version`.

![image-13](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/fac28c12-aa4b-4121-b1b7-436b1f9e705f)

![image-14](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/2daa4a4c-8445-4738-99d2-d6b429b841bd)
 <br><br>


Type `pip install --upgrade pip` in the command prompt to upgrade the pip version as well.

For macOS, type `pip3 install --upgrade pip`.

![image-16](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/3cb81a8f-f7ed-4e73-a35b-15de8383c66f)


We recommend rebooting your computer after the new Python installation is complete.
</details>

---


<details>

**<summary>Why Install Python 3.9.13 (an Older Version)?</summary>**

### Why Install Python 3.9.13?
This is because 'tensorflow', a required package for the AI image processing library 'roboidai' used with the Hamster AI Camera, only supports Python versions from 3.9 to 3.11.

![image-1](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/7fdf6118-c75b-4614-aca1-b4949eb0cdae)


![image-2](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/0cc68687-01d6-4f11-af55-6b096372d40b)
![image-3](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/098525b3-3c32-48e4-b66d-b657facbe94c)



Similarly, 'mediapipe', a library for tracking hands, faces, etc., is supported for Python 3.8 through 3.11.

![image-4](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/02e07add-2c64-4794-8aa3-de751b18a964)


Installing these packages on other Python versions may cause errors.<br><br>

### Compatibility of roboidai and mediapipe when a higher version is installed after Python 3.9
<details>
<summary>Open</summary>

Version Check<br>
![image-76](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/dc39ae5b-7a90-4530-93ad-6766b6b2f966)
<br><br>

Even if roboidai installs smoothly on version 3.12, mediapipe installation will result in an error.<br>
![image-77](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/991d63a8-773f-4947-a906-5497d27bd4dd)
<br><br>

In this case, you can confirm that mediapipe installs correctly after downgrading Python to version 3.9.<br>
![image-78](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/9d0c0faf-0cdc-4e89-98d3-f0f746cf8be7)
 <br><br>



</details>


</details>

---

<br>

Access https://www.python.org/ and select the version compatible with your computer under Downloads, as shown in the image below. <br>(This document is written based on Windows.)

<br>

The Python version to install is **'Python 3.9.13'**. <br>
![image](https://github.com/RobomationLAB/BeagleAPI_KR/assets/93518556/5cf19e13-7a47-4af3-9b74-783d9963c7c3)

**[How to check if your PC is 64-bit or 32-bit]**

<details>
  
<summary>
Click to expand
</summary>
    
Press (Windows) + R on your keyboard. In the window that appears in the bottom left, type `msinfo32` and click OK. <br>
![image-20](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/aa42d510-32fe-4c2b-a6b4-e322c9b7353d)

<br><br>
Check the 'System Type'. In my case, it says 'x64-based PC', which means 64-bit. If it says 'x32-based PC', it is 32-bit. <br>
![image-21](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/1cda775f-7911-4682-b813-45a93d5fa83c)

<br><br>

</details>

<br><br>

Install the installer matching your PC. (Most modern PCs are 64-bit, so use the 64-bit installer.)<br>

![image-22](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/3205914d-540b-485c-9c9c-1c89c55a83ae)

<br><br>

Click the file icon in the top right of your browser, then click the folder icon to locate the downloaded file. <br>
![image-26](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/941eac1c-240c-445d-b162-80a0dad8f76a)

<br><br>

Run (double-click) the 'python-3.9.13-amd64' file in the popup window. (The filename may vary slightly depending on your computer.) <br>
![image-27](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/3e9a69d8-eac5-4ac6-b4ef-113b8be00175)

<br><br>

A new window will appear. Check the box for ‘□ Add Python 3.9 to PATH(Essential)’ at the bottom, then click ‘Install Now’. <br>
![image-28](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/cf154494-e025-4ea3-acd9-9695a67d1d8c)

<br>The installation will proceed as follows:<br>![image-29](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/be506b0f-9eed-4051-a430-1e39c5892402)

<br><br>

When the Setup is successful, click the ‘Disable path length limit’ button. <br>
![image-30](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/c8e966b1-b311-40b4-807f-d9b342756a77)
 <br>Click 'Yes' on the popup to complete the Python installation.<br><br>

To verify if Python was installed successfully, press (Windows) + R, type `cmd`, and click OK.<br>
![image-31](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/aba32681-12fd-445f-b05e-28d95cc902e1)
 <br><br>

The following window will appear. This is called the Command Prompt or Terminal. <br>
![image-33](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/d973f336-e98a-4ea7-b838-5dfeb1df153d)
 <br><br>

Type `python` in this window and press Enter. You should see "Python 3.9.13", confirming it is installed correctly. <br>



<br><br><br>

## 2. Visual Studio Code Installation
Now, let's install Visual Studio Code (VSC) as the development environment for using Python. <br>
Go to https://code.visualstudio.com/ and click the 'Download for Windows' button. <br>
![image-35](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/37f61830-4441-474b-ae8c-d3d21459fbfd)

<br><br>

Once you click Download, the VSCodeUserSetup file will be downloaded.
Open the folder and double-click the file to proceed with the installation. <br>
![image-36](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/66eb3fe8-6beb-44fe-bba4-6815eb561768)

<br><br>

Click 'I accept the agreement(A)' in the setup window.<br>
![image-37](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/085c2c05-226d-458e-a505-b71475c6c969)

<br><br>

Check the boxes for ‘Add "Open with Code" action to Windows Explorer file context menu’ and click ‘Next(N) >’. <br>
![image-38](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/646a32a5-a8af-4803-b057-f9cc324b2ed8)
 
![image-39](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/97607a38-459c-4ca3-8971-5d94f437597d)<br>
![image-40](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/157fe5b4-d4a7-4102-ac38-c6e96cdd7668)
<br>
![image-41](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/49f0c98e-d768-4eb8-ae84-67067ef473a9)

<br><br>

Once Visual Studio Code is installed and launched, click on 'Extensions' on the left side of the window. <br>
![image-42](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/598d313d-6eb3-442f-94f0-17a33fddd6fe)

<br><br>

Search for 'python' in the search bar and install both 'Python' and 'Python Debugger'.<br>
![image-43](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/1c5ba450-4a0c-4c1b-9c90-d11bb7167651)

<br>Installation is complete.<br>
![image-44](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/bc65f62c-06f3-428d-be78-7eaa3f580638)


<br><br><br>



## 3. Starting Python Work in VS Code

Click the folder icon, then click the 'Open folder' button.<br>
![image-50](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/12b5e002-df98-45e2-86d4-3fd04b87a70d)
<br><br>

In the popup, click Local Disk (C:) and create a 'New Folder'.<br>
![image-51](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/a2d0fc47-7c5a-4899-95e3-35a901b7c30d)
<br><br>

Create a new folder to save your Python projects. We named it ‘Python_WorkSpace’ for clarity.
Click ‘Select Folder’.<br>
![image-52](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/abd5df58-54a8-4c13-9c8a-dc8f1d6b64da)
 <br>This will take you back to VS Code.<br><br>

Now you can create and run a new Python file. Click ‘PYTHON_WORKSPACE’ and then the ‘New File...’ icon.  
Enter `hello.py` in the filename box.<br>
![image-53](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/8d9b369e-fd09-4a2a-94d7-c0ed32bf7c7f)
<br><br>

Before coding, open the terminal.<br>
Press `Ctrl + Shift + P`, type `terminal`, and select 'Toggle Terminal'.
(You can also use the shortcut `Ctrl + \`` to toggle the terminal window.)<br>
![image-54](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/62b0d2c1-d5ea-4e58-9b42-a120cde3e1ca)
 <br><br>

The terminal window appears at the bottom of VS Code.
Now, type `print("hello")` in the `hello.py` file and run it.<br>



1. Type `print("hello")` in the `hello.py` file.

![image-55](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/bdc1499b-7e06-4709-af0b-183d5bf7446e)

2. Save (`Ctrl + S`) and debug (Press key `F5`).<br> For the first debugging session, a window will appear. Click 'Python Debugger'.

![image](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/9dc77cdb-ce8f-469c-a3f9-2de03ae8620e)

3. Select 'Python File'.

![image](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/238d1a14-1ac5-4c5a-bf4d-9705cd466f0b)

4. Verify the 'hello' output in the Terminal.

![image](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/8a6d02cf-104c-4eb0-b10c-a59883f2c2f5)

<br><br>
You can manage your files in the `Python_WorkSpace` folder on Local Disk (C:).<br>
![image-58](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/f3bc8760-45a7-422c-9478-94f939c63b7c)
 <br><br>

You can see that the `hello.py` file has been created. <br>
![image-59](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/578bfefb-5d57-4acf-b432-5be2f2cac201)
 <br><br>

<br><br><br><br>








# Checking and Removing Python Version

## Checking Python Version

Press (Windows) + R, type `cmd`, and enter the Command Prompt.<br>
![image-61](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/b37883ef-ae1f-4076-8078-aeb1c1c1df71)

<br><br>

Type `python --version` in the command prompt and press Enter.<br>
![image-62](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/d47c3edd-2600-4a09-a0f4-75b97d867e3a)
 <br><br>

The output below shows the Python version currently installed on your PC. <br>
![image-63](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/6c0a6576-5c35-425f-a6de-5919c0f2d4a0)
 <br><br>

<br><br><br>
## How to Remove Python
### Control Panel

Click File Explorer (![image-64](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/d52e570d-0b3f-4c28-b8ad-150890a38684)
) and search for 'Control Panel' in the top bar.<br>
![image-65](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/3bb1edab-f8ff-4b13-8260-8d2120e06e47)
 <br><br>

In the Control Panel window, click 'Uninstall a program'. <br>
![image-66](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/10ff43e8-400f-413b-8a9b-6d534f7c8c03)
 <br><br>

Search for 'python' in the top right. <br>
![image-67](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/92f0cd65-ec76-4cad-98f7-f29d15ba4255)
 <br><br>

Remove all programs found. <br>
Right-click → Uninstall <br>
![image-68](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/62f25c8e-5650-4e17-be4d-e8b439446964)
 <br><br>

A popup window will appear as it uninstalls. <br>
![image-69](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/6fb58f26-4485-4aa5-ad37-cd9a90053ee5)
 <br><br>

Similarly, uninstall the 'Python Launcher' using the same method. Click 'Yes'.<br>
![image-70](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/610ecf92-434c-4cb5-b7eb-fc6229c519f8)
 <br><br>

<br><br><br>

___

### Complete Deletion when Changing/Removing Python Versions (AppData Deletion)


<details>
<summary>Click to expand</summary>
This method involves directly deleting files from your SSD, so we recommend doing this only after following the steps above.<br>
Go to Local Disk (C:) → Users.<br>

![image-71](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/8e13db58-f4a7-4679-90d7-8c91652d80e1)
 <br><br>

Enter the folder named after your PC.<br>
![image-72](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/86314415-b4be-417d-8fdf-da573d3b3b20)
 <br><br>

Click the '...' button (See more) and click 'Options'.<br>
![image-73](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/4eed450c-e929-46f5-b50d-09b57505d827)
 <br><br>


In Folder Options > View > Hidden files, folders, and drives, check 'Show hidden files, folders, and drives'. Now the hidden ‘AppData’ folder will be visible.<br>

![image-74](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/96b7ba9a-f13b-467f-8991-0536f37c093c)
 <br><br>

Once you find the AppData folder, follow this path:<br>
C:\Users\Your_PC_Name\AppData\Local\Programs\Python<br>
**AppData → Local → Programs → Python**<br>
![image-75](https://github.com/RobomationLAB/BeagleAPI_KR/assets/160319639/b7b9109f-982b-4bf3-9a36-14665f8c940e)
 <br><br>

After deletion is complete and before you try to run a new version of Python, we recommend rebooting (restarting) your PC.
</details>

<br>

___