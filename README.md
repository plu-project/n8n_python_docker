(中文翻譯在後半段 by Gemini)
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
--------------------------------------------------------------------------------------------------------------------

# 建置 Docker Image 的步驟 (Windows)

在 Windows 上建置一個包含 n8n 和 Python 的 Docker image，使用官方 n8n Docker image 和 Python 虛擬環境。

## Python 模組說明

環境中已安裝 PyPDF2。若要安裝其他 Python 模組，只需在 DOCKERFILE 中替換 PyPDF2 或是將模組名稱加在它後面即可。

## 步驟：

1. 安裝 Docker Desktop。

2. 如果 Docker Desktop 正在運行，它會顯示在 Windows 系統匣圖示中，也就是工作列中被 ∧ 隱藏的圖示內。

3. 下載此 DOCKERFILE，或者將 DOCKERFILE 的內容複製並貼上到一個名為 DOCKERFILE 的本地檔案中。

4. 在 Windows 上，搜尋 Windows PowerShell。

5. 在開啟的終端機中，輸入 chdir 指令前往 DOCKERFILE 所在的目錄。例如：

    ```
    chdir %HomePath%\Downloads
    ```

6. 運行以下指令來建置 Docker image：
    ```
    docker.exe build -t n8npython .
    ```

7. 運行以下指令並在輸出中看到 n8npython，以檢查 Docker image 是否成功建置：
    ```
    docker.ext image list
    ```
