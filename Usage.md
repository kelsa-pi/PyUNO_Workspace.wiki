
* **Start LibreOffice from the command line**

  `soffice "--accept=socket,host=localhost,port=2002;urp;StarOffice.ComponentContext" --writer --norestore`

  `/opt/libreofficedev5.4/program/soffice "--accept=socket,host=localhost,port=2002;urp;StarOffice.ComponentContext" --writer --norestore`

* **Start Dash-like offline documentation browser**

* **Open your project in editor**

  ![Set breakpoints](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/editor.png)

* **Set breakpoints in the source code**

  Left click in the very small column just after the line number's column.
   
  ![Set breakpoints](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/breakpoints.png)

  Please note, in order to show property or method in workspace or shell use the debug toolbar buttons to move to the next line.

* **Run source code in the editor** 
  
  Menu `Run -> Run file as script`

* **Debugging**
  
  Double clik on property or method to drill down or move to next line.   

  Use the toolbar buttons to move to the next line.
 
  ![Debug toolbar](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/debugtoolbar.png)

  More information about debugging with Pyzo you can find [here](https://www.youtube.com/results?search_query=Pzyo+python)

* **Examine property or method** 

  In PyUNO_Workspace double clik on property or method to drill down 
  
  ![Drill](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/workspaceobject.png)

  or find more information with right clik on property or method

  ![Information](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/contextmenu.png)

* **Examine variable value in shell**
  
  ![Variable](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/variableinshell.png)

* **Set arguments**

  Write argument ("Standard") and double click on method (getByName)
  
  ![Argument](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/argument.png)

* **Insert code in editor**
  
  Pres icon ![](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/inserticon.png) to insert code at cursor position
  
  ![Insert code](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/insertcode.png)

  Inserted code in the script 

  ``` 
  initial_target = document.BasicLibraries
  item = initial_target.getByName("Standard")
  ```

**Pyzo IDE in action**

![Pyzo IDE](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/example4.png)

