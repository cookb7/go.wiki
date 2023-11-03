# Debugging Go in Visual Studio Code
1. Open a workspace folder with the desired file to debug. File → Open Folder…

![image](https://github.com/cookb7/go/assets/97055934/fefe242f-f241-433a-b0d3-58ef8d3e0a9e)

2. Install the Go extension. Open the extensions on the left side and search Go.

![image](https://github.com/cookb7/go/assets/97055934/93c295fc-cbc9-4264-be5c-1e96d183b162)

3. Install the Go extension from go.dev. Reload the workspace if needed.

![image](https://github.com/cookb7/go/assets/97055934/d4ad36df-80e7-433b-a601-771ca6e07adb)

4. Open the debugging tab on the left side. Click on the ‘create a launch.json file’.

![image](https://github.com/cookb7/go/assets/97055934/0bfc2de2-a474-4b5f-b88d-df70fcf62b80)

5. Select the ‘Go Launch Package’.

![image](https://github.com/cookb7/go/assets/97055934/2f5fbfcd-7a0d-4c50-80a1-c9c6c421be8c)

6. A generic configuration will be generated. This will need to be edited to use the file you want to debug.

![image](https://github.com/cookb7/go/assets/97055934/273e5954-1c82-41c1-9020-9523bfd6851b)

7. Change the ‘mode’ to the corresponding file type you want to debug.

a. ‘debug’ builds and debugs a main package.

b. ‘test’ builds and debugs a test file.

c. ‘exec’ debugs a precompiled binary.

d. ‘auto’ automatically chooses between ‘test’ and ‘debug’ depending on the file.

8. Change the ‘program’ to use the file you want to debug. See example below.

![image](https://github.com/cookb7/go/assets/97055934/616ed336-64f8-4aad-8817-accddb36a1d3)

9. Set break points by clicking in the space next to the line number.
10. Run the debugger by clicking on the play button or F5 on the keyboard.

![image](https://github.com/cookb7/go/assets/97055934/b7b7494d-d404-4ea1-8159-a51e9b244be1)
