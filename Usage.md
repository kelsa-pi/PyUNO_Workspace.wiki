
* **Start LibreOffice from the command line**

  `soffice "--accept=socket,host=localhost,port=2002;urp;StarOffice.ComponentContext" --writer --norestore`

  `/opt/libreofficedev5.4/program/soffice "--accept=socket,host=localhost,port=2002;urp;StarOffice.ComponentContext" --writer --norestore`

* **Start Dash-like offline documentation browser**

* **Open your project in editor**

  ![Set breakpoints](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/editor.png)

* **Set breakpoints in the source code**

  Left click in the very small column just after the line number's column.
   
  ![Set breakpoints](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/breakpoints.png)

* **Run source code in the editor** 
  
  Menu `Run -> Run file as script`

* Debugging
  
  Move to next line or select property or method in workspace  

  Use the toolbar buttons to move to the next line.
 
  ![Debug toolbar](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/debugtoolbar.png)

  More information about debugging with Pyzo you can find [here](https://www.youtube.com/results?search_query=Pzyo+python)

* Examine property or method 

  With double clik on property or method drill futher 
  
  ![Drill](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/workspaceobject.png)

  or find more information with right clik on property or method

  ![Context](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/contextmenu.png)

* Set argument

  Write argument ("Standard") and double click on method (getByName)
  
  ![Context](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/argument.png)

* Insert code in editor
  
  Pres icon ![](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/inserticon.png) to insert code at cursor position
  
  ![Context](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/insertcode.png)

  Inserted code in the script 

  ``` 
  initial_target = document.BasicLibraries
  item = initial_target.getByName("Standard")
  ```
![Context](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/example4.png)

