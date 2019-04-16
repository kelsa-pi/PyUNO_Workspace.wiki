
* **Install PyUNO Workspace**

  Copy `pyzoPyUNOWorkspace` directory from this repo to `$PYZO_INSTALL_PATH/pyzo/tools` or `$USER/.pyzo/tools`directory.
      
* **Before you get started**

  * Create shell
    
    When Pyzo starts, a default shell is created ![Set breakpoints](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/shelltoolbar.png). Type `import uno` in the default shell. 

    If you do not see an error, go to section Configure shell. 

    If this is not the case you must create a new [shell](http://www.pyzo.org/shellconfig.html). In option `exe` put the location of Libre Office's Python (eg. `/opt/libreoffice5.4/program/python`).

   * Configure shell
       
       Set option `File run at startup`

       In option `startupScript` set full path to `unoinspect.py` inside PyUNO workspace directory (eg. `$USER/.pyzo/tools/pyzoPyUNOWorkspace/unoinspect.py`)

       
      ![Shell Configurations](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/configurations.png)
       

  * Activate PyUNO Workspace

    Activate plugin by going to `Tools -> PyUNO Workspace`
