# Building a docker image on Windows containing n8n and python using the official n8n docker image and a python virtual environment.
## PyPDF2 is installed in the environment. To install other python modules, simply replace the PyPDF2 in the DOCKERFILE or add the module names after it.

## Steps:
1. Install the Docker Desktop
2. If the Docker Desktop is running, it should show up in the Windows system tray icons, i.e. the hidden icons hidden by the ^ in the taskbar.
3. Download this DOCKERFILE or copy and paste the content of the DOCKERFILE in a local file called DOCKERFILE.
4. On Windows, search for the Windows PowerShell
5. In the opened terminal, go to the directory where the DOCKERFILE is, by typing the chdir command in the terminal. For example:
```
chdir %HomePath%\Downloads 
```
6. Run the following command to build the docker image 
```
docker.exe build -t n8npython .
```
7. Check if the docker image is successfuly built by seeing n8npython in the output of the following command:
```
docker.ext image list
```

