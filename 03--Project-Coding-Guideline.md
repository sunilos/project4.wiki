# Bean
1. Beans represent database or domain model.
1. Ideally, one bean is created for one table.
1. Each bean will inherit BaseBean class.
1. Bean must override getKey() (returns primary key ID) and getValue() (return name) methods.  Both methods are used to create a dropdown list which is used for preload data.

# Model
1. Model performs business and database CRUD operations using add(), update(), delete(), findByPK() methods.
1. Model will log messages using the Log4J Logger object.
1. Model will have findPK() method. That generates next primary key of the newly adding record. 
1. Model will have to find*() methods to find records by unique keys or composite keys.
1. Model will use a limit query for pagination in search() and list() methods.
1. Model will open and close the database connections using JDBCDataSource object. JDBCDataSource represents data connection pool.
1. Methods add() and update() will raise DuplicateRecordException exception in case of duplicate records are added or updated.
1. Model will accept and return data in the form of beans.
1. Each model class must inherit BaseModel class.
1. Each model class must override getTable() method that returns table name of the model.
1. Each model must implement abstract methods of the BaseModel class.

# Controller
1. It contains navigation logic.
1. mapping url will have /ctl/ClassName naming convention.
1. Controller will inherit BaseCtl.
1. Controller will never override service() method.
1. Controller will override validate() method to perform input validations. Validation error messages will be stored in response scope.
1. preload() method will be overridden to store preloaded data in the request scope.
1. populateBean() method will be overridden to bind request parameters to the bean object.
1. populateDTO() method will be called from populateBean() to populate common attributes createdBy, createdDate, modifiedBy, and modifiedDate.


 