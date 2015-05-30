### Create an ASP.NET empty web application

Using Visual Studio 2015, create an ASP.NET Web Application, named the project WAQSWorkshopServer and the solution WAQSWorkshop:  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-01.png)  

Then, choose the empty template:  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-02.png)


### Import the [database](https://github.com/MatthieuMEZIL/waqs-workshops/blob/master/DB/Northwind.mdf)

Right click on the project in the Solution Explorer Windows / Add / Add ASP.NET Folder / App_Data:  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-03.png)  

Download https://github.com/MatthieuMEZIL/waqs-workshops/raw/master/DB/Northwind.mdf and save the file in the App_Data folder created above.  

Then right click on App_Data folder / Add / Existing Item…  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-04.png)  

And select the Northwind.mdf file you just downloaded.


### Create an edmx from DB including Customers, Employees, InvoiceDetails, Invoices, OrderDetails, Orders and Products tables

Now that you have the database, you will create an edmx. 
Right click on your project, Add / New Item…  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-05.png)  

Select ADO.NET Data Model in Data tab:  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-06.png)  

And name it Northwind.  

After clicking on Add, you should have this screen:  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-07.png)  

Keep the default selection (EF Designer from database) and click on Next.  

Then select your database.  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-08.png)  

Use EF6  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-09.png)  

Finally select tables you want to work with: Customers, Employees, InvoiceDetails, Invoices, OrderDetails, Orders and Products  

![](https://raw.githubusercontent.com/MatthieuMEZIL/waqs-workshops/Images/W00-10.png)  

Now that you have your entity data model, you are ready to use WAQS.

Your solution should be the same than [this one](https://github.com/MatthieuMEZIL/waqs-workshops/tree/master/Workshop00).
