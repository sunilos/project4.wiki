# **Architecture**

1. Which architecture is used by Project 4?
1. What is the advantage of MVC architecture?
1. What are the responsibilities of the Model, View, and Controller components?
1. How many types of logic are there?
1. Which logic will you write in different MVC components?
1. How many MVC guidelines are there?

***
# **Utility Classes**

1. What is the purpose of the DataUtility class?
1. What is the use of the DataValidator class?
1. What functionality is provided by the HTMLUtility class?
1. Why do we use the ServletUtility class in MVC projects?
1. What is the role of the PropertyReader class?
1. What is the EmailMessage class used for?
1. How does the EmailBuilder class work in the project?
1. What is the purpose of the EmailUtility class?
1. What is the use of the JDBCDataSource class in the application?

## DCP
1. How do you write[ DCP](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1FQM1-ZGsIBFoU7u8NkfOx631mkuVh427/edit)?  What are the advantages of DCP?
1. Which library have you used for DCP?
1. Why did you use the c3p0 library?
1. What are the maximum connection pool size and minimum connection pool size?
1. Which design patterns are used by JDBCDataSource

## Property Reader
1. How do you externalize application configuration parameters
1. What is the extension of your configuration file?
1. How do you read properties files?
1. Which configuration parameters will you keep in the properties file?

## Email
1. Which API will you use to send emails?
1. How do you attach documents with an email?
1. What is the advantage of EmailUtility
1. Which version of JavaMail API are you using?
1. Which design pattern is followed by EmailBuilder
1. Which classes of JavaMail API will you use for sending an email?
1. Which properties will you set to configure JavaMail session?

## DataValidator
1. How do you perform input validation in your application?
1. What is the significance of DataValidator
1. What are the different methods in DataValidator class?
1. How do you validate an email id?

## DataUtility 
1. How do you convert request parameters to Java types?
1. What is the significance of[ DataUtility](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1IPGFUB5qnLmCJ9s4A6QFKPfVqGpg2Rsf/edit) class?
1. What are the different methods in DataUtility class?
1. How do you format a date?

## HTMLUtility
1. Why do you use[ HTMLUtility](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1Bxq9neC4eRCV7oyCD4ODwZ-4IaBrkPSb/edit) class?
1. What is the significance of HTMLUtility class?
1. How do you display drop down list using HTMLUtility?
1. ServletUtility
1. Why do you use[ ServletUtility](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1twBibkIHQH2acgTbiGylapS3b6v08Uu9/edit) class?
1. What is the significance of HTMLUtility class?

# Bean
1. Why do you use[ BaseBean](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1nkOyY1oFStmKxzAK1GXfu8BBmtP-PXHX/edit)?
1. Why do you use ID as non business primary key?
1. Why does BaseBean have createdBy, createdDate, modifiedBy and modifiedDate  attributes?
1. Why did you implemented[ DropdownListBean](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1sVHfwMKaUtzxHtrIEwQaz3E_dA6aH9Mf/edit) interface

# Controllers
1. What type of logic are contained by a controller?
1. Why do you use[ BaseCtl](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1zP4R_9IJDpNi2VtXkt57cINRzACupH9Z/edit) class?
1. Why did you override service() method in BaseCtl class?
1. Why do you have two methods doGet and doPost in each controller ?
1. * What is the naming convention of controller?
1. * Why do you always go to controller before going to view?
1. * How do you perform programmatic input validation in controller?
1. * What is the scope of input validation error messages?
1. * In which cases validate() method will not be called?
1. * What is pre-load data?
1. * How do you load pre-loaded data?
1. * How do you convert request parameters into bean?
1. * How do you apply Front Controller to entire application?
1. * What is the responsibility of[ Front Controller](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1UpMbYW0rucxjCZW5ITeE987HMQU-VUG8/edit)?
1. * Why have you defined urls of all views and controllers in an interface?
1. * How do you apply pagination in app?
1. * How do you send email notification from controller?

# Views
1. What type of logic are contained by a view?
1. How do you create[ html list](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/16_J0tC2niY3sg7dOO4WKXJNOtRyJYdaz/edit) in the view? 
1. How do you display error messages in view?
1. Why do you use HTMLUtility class  in a view?
1. How do you apply[ search](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1tHTpKLm4KgVhcoj0EKR2RQWx6R88tkYY/edit) on a view?
1. How do you format and print a date at view?
1. What changes will you make on view, controller and model if you have to add one more search field at view?

# Models

1. What type of logic is contained by a model?
1. How do you handle a transaction in the model?
1. What query will be generated in case of[ pagination](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/12zQUDE82WJpu3js7L0mB0fGkzo9klED6/edit)?
1. Container
1. Which server are you using in your application?
1. How do you get an object of[ session](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/15hqoh1bC40WRzKUXvF5PfyP-YZ4nivzH/edit) in your controller?
1. How do you track a session?
1. How do you configure[ Front Controller](https://sites.google.com/d/1cpDroO7RNKXAQ2-tJMpYRR9ifu_wUSvM/p/1UpMbYW0rucxjCZW5ITeE987HMQU-VUG8/edit)?
1. How do you make a build and what is the extension of the build file?
1. Where do you deploy your build?

# Tools
1. How do you do code versioning?
1. How do you check out code from Git?
1. How do you check in code to Git?
1. What is branching in Git?

# Code
1. Must be able to explain the logic of code and classes of implemented Usecase.
1. Must be able to make build war file, and deploy them before faculty.