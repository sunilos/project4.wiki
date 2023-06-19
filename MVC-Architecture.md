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

## The Model
The Model consists of persistent data and business methods that facilitate business operations and database storage. Ideally, each Model corresponds to a single RDBMS table, and each instance of a Model represents a record within that table. Within the Model, you will find business logic, data access logic, and integration logic, all working together to execute business operations and manipulate the database.

## The View
View components have the responsibility of rendering the graphical user interface, allowing users to input data through UI input forms and view application data in various reports.

The View incorporates presentation logic and showcases data obtained from the Model object. If there are any changes in the Model data, the View will reflect those changes accordingly.

To display the Model object at the user interface, the View retrieves its data from the Controller.

Upon a user action, such as a button click or a menu item selection, the View sends its data to the Controller.

Ideally, each View is associated with one Controller. However, in situations where a large data record needs to be displayed in groups on the UI, multiple Views may share a single Controller.

In web applications, the View is implemented through JSPs, while in desktop applications, the View is implemented using Swing/AWT Frame classes.

## The Controller
Controllers contain navigation logic and are responsible to perform business operations submitted by View with the help of Model.
 
Navigation logic are used to determine the next View to be displayed after the successful or unsuccessful execution of a business operation.

The View submits data to the Controller when user clicks on a button or clicks on a menu item from UI.  Controller populates submitted data into the Model and calls a business method to perform a business operation. After performing business operations Controller forward control to the next View. 

Web applications implement Controller using Servlets. Desktop applications implement Controller using listener classes.