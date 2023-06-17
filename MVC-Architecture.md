MVC is a framework methodology that separates an application's code implementation into three components model, view, and controller.  Each component contains different application logic. 

Application logic can be categorized into five categories 

1. **Presentation Logics:** This is the set of control statements that decide the look and feel of an application’s user interface. It is also called View Logic.  JSP pages and Swing/AWT Frame classes represent view logic.

1. **Control Logics:** This is the set of control statements that decide the navigation of the user interface that falls under this category. It will conditionally decide which next page will be displayed to the User. These are also known as navigation logic.

1. **Business Logics:** This is the set of control statements that perform business operations. Operations such as fund transfers, changing passwords, book orders, and payments are examples of business operations.

1. **Data Access Logics:** This is the set of control statements that perform database manipulation called Data Access Logics.  JDBC or SQL calls to manipulate data in the database are called data access logic.

1. **Integration Logics:** This is the set of control statements that integrate an application with other applications or servers.  For example, SMS server, FTP server, and Email server integration code is part of these logics.

The above logic is distributed into three MVC components.  The view contains presentation logic, Controller has navigation logic, and the Model has the rest of the logic.


![MVC1](https://github.com/sunilos/project4/assets/15119628/4362b37f-b6c7-4537-8789-093c8899482c)

![MVC2](https://github.com/sunilos/project4/assets/15119628/5eb70617-fe73-42bb-89d6-cb6a18d60b5f)

Figure: MVC Architecture
