
* **Install PyUNO Workspace**

  Copy `pyzoPyUNOWorkspace` directory from this repo to `INSTALL_PATH/pyzo/tools` directory.

* **Install documentation offline browser (optional)**
    
    * Install Dash-like offline documentation browser:
    
      Linux: [Zeal](https://zealdocs.org/)
    
      OS X: [Dash](https://kapeli.com/dash) 
    
      Windows: [Velocity](https://velocity.silverlakesoftware.com/)
    
    * Generate UNO docset for Dash

      Follow this instruction [UNO2Dash](https://github.com/kelsa-pi/UNO2Dash)
      
* **Install unostarter module (optional)**
  
  Download or clone repo [unostarter](https://github.com/kelsa-pi/unostarter)

* **Before you get started**

  * Set shell for PyUno
    
    When Pyzo starts, a default shell is created.
    
    ![Set breakpoints](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/shelltoolbar.png)
 
    Type `import uno` in the default shell. 

    If you do not see an error, everything is OK. 

    If this is not the case you must create a new [shell](http://www.pyzo.org/shellconfig.html).

    In option **exe** put the location of Libre Office's Python (eg. `/opt/libreoffice5.4/program/python`)

  * Activate PyUNO Workspace

    Activate plugin by going to `Tools -> PyUNO Workspace`

* **Activate Dash and/or unostarter support (optional)**

  * In PyUNO Workspace select checkbox and hit Save button.
  
    ![Options](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/options.png) 
  
  * Click on `Tools -> Reload tools`.

* **Create your project with unostarter module (optional)**

  * Copy `my_project` to `LIBREOFFICE_PATH/4/user/Scripts/python` directory.
