Visual studio code is a lightweight editor with plugins available to run and debug Python, C++, etc. and perform automatic linting. Watch this video for setup: https://www.youtube.com/watch?v=-nh9rCzPJ20  
  
Download link is here: https://code.visualstudio.com/download  
  
**Download These Extensions**  
*  C/C++
*  CMake
*  Python  
*  Code Runner  
  
These will grab you some other packages automatically as well.  
  
To configure your VSCode, go to the **settings** button in the bottom left. Then click **settings**. You can select the desired options. Alternatively, you can click "Edit in settings.json", a file stored within the `.vscode/` directory automativally. This file is updated whenever you change your settings using the GUI. Directly editing this file is a good way to change settings from default. An example is shown here:  
```
*** settings.json *** (NOT PART OF FILE)

{
    "window.zoomLevel": 1,
    "workbench.editorAssociations": {
        "*.ipynb": "jupyter.notebook.ipynb"
    },
    "editor.formatOnSave": true, // Format code to look nice on saving
    "code-runner.showExecutionMessage": false // only print program output, not the actual run command
}
```
  
To create a Python virtual environment (where you will download a specific version of Python and sub-packages), use:  
```
# macOS/Linux
# You may need to run sudo apt-get install python3-venv first
python3 -m venv <PATH_AND_NAME_FOR_VENV>

# Windows
# You can also use py -3 -m venv .venv
python -m venv <PATH_AND_NAME_FOR_VENV>
```
This will allow you to control which packages your software relies on.
