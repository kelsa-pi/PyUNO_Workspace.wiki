
* **Start LibreOffice from the command line**

  `soffice "--accept=socket,host=localhost,port=2002,tcpNoDelay=1;urp;StarOffice.ComponentContext" --norestore`

  `/opt/libreofficedev5.4/program/soffice "--accept=socket,host=localhost,port=2002,tcpNoDelay=1;urp;StarOffice.ComponentContext"  --norestore`

* **Open your macro file in editor**

   Create your macro file, or copy template `simple_macro.py` to `LIBREOFFICE_PATH/4/user/Scripts/python` directory.
   
   Name your context variable `ctx`(see `simple_macro.py` for example)   
      
* **Set breakpoints in the source code**

  Left click in the very small column just after the line number's column.
   
  ![Set breakpoints](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/breakpoints.png)
  
  Please note, in order to show property or method in workspace or shell use the debug toolbar buttons to move
  to the next line/breakpoint.
  ![Debug toolbar](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/debugtoolbar.png)

* **Run source code in the editor** 
  
  Menu `Run -> Run file as script`

* **Debugging**
  
  Use the debug toolbar buttons to move in the editor to the next line/breakpoint.
  
  Double clik on property or method in workspace to drill down. 
  
  More information about debugging with Pyzo you can find [here](https://www.youtube.com/results?search_query=Pzyo+python)

* **Examine property or method** 

  In PyUNO_Workspace:

    * one clik on property or method to show API reference 
    * double clik on property or method to drill down or
    * find more information with right clik on property or method. 
  
  ![Drill](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/workspaceobject.png)


* **Examine variable value in shell**
  
  ![Variable](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/variableinshell.png)

* **Set arguments**
    
    * Write argument in Arguments text box and double click on appropriate method.
  
      Examples:
        * "Standard" = object.getByName("Standard")
        * 0 = object.getByIndex(0)
        * [space] = object.getMethod( )
      
      ![Argument](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/argument1.png)

    * Select Index or Name from dropdown box
      
      ![Argument](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/argument.png)

* **Insert code in editor**
  
  Pres icon ![](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/inserticon.png) to insert code at cursor position
  
  ![Insert code](https://github.com/kelsa-pi/PyUNO_Workspace/blob/master/images/insertcode.png)

  Inserted code in the script 

  ``` 
  initial_target = document.BasicLibraries
  item = initial_target.getByName("Standard")
  ```

