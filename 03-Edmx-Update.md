For the next workshop, you will need to use product categories.  

However, we did not import this table in our edmx. So we will do it now.  

Double click on your edmx in the solution explorer.  

Then right click on the blank part of the designer.  
You should have this context menu  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W03-01.png)  

Then click on Update Model from Database...  

Select Categories in the update wizard window and click on Finish.  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W03-02.png)  

Now if you save your changes it will be long. In order to avoid to lose time, click on Properties in theedmx designer context menu we used above and set Transform Related Text Templates On Save to false.  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W03-03.png)  

Now you can save you edmx.  

The lest thing to do is to regenerate WAQS code.  

For this, right click on one of the project in the solution explorer and click on WAQS / Update Solution Generated Code.  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W03-04.png)  

Then you will see a log windows that will close itself when all the generation will be successful.   