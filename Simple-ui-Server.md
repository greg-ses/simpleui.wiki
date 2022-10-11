Welcome to Simple-ui Server!


# Debugging

## vsCode

1. Open your `simpleui` folder in vscode
2. Download the `Docker` extension to your vscode  (extension ID: `ms-azuretools.vscode-docker`)
3. Open a terminal and run the command `bash run-dev-env.bash debugserver`
    * This will start `base_app`, but not `simpleui-server`
4. Click on the `Docker` extension
5. At the top of the `Docker` extension, locate the `Individual Containers` tab in the `CONTAINERS` section
    * Use the picture below as reference
6. Find the `sui-dev-image` container and right click it and a little menu should popup
7. Select `Attach Visual Studio Code`
8. A new vsCode window should popup, this window is attached to the `sui-dev-container`
9. Select `File` -> `Open Folder` and navigate to `/usr/src/app`
10. There should be a `.vscode` folder containing a `launch.json` file within `/usr/src/app`
    * If the `.vscode` folder is not there, something must of gone wrong in `run-dev-env.bash` or either of the install scripts
    * If you do not have `.vscode` and `launch.json` in `/usr/src/app`, you ****cannot**** debug `Simpleui-server`
11. To start a debugg session, go to `Run` -> `Start Debugging` or press `F5`


![image](https://user-images.githubusercontent.com/110923569/195150129-0a653870-8362-49a4-b215-b4a9ce8371c5.png)


## Webstorm

* work in progress