# Bean
1. Beans represent database or domain model.
1. Ideally, one bean is created for one table.
1. Each bean will inherit BaseBean class.
1. Bean must override getKey() (returns primary key ID) and getValue() (return name) methods.  Both methods are used to create a dropdown list which is used for preload data.

# Model
1. Model performs business and database CRUD operations.
1. Model will log messages using the Log4J Logger object.
1. Model will have findPK() method.
1. Model will have to find*() methods to find records on unique and composite keys.
1. Model will use a limit query for pagination.
1. Model will open and close the connection from JDBCDataSource.
1. add() and update() methods will raise DuplicateRecordException exception in case of duplicate record.
1. Model will accept and return only beans.

# Controller
1. It contains navigation logic.
1. mapping url will have /ctl/ClassName naming convention.
1. Controller will inherit BaseCtl.
1. Controller will never override service() method.
1. Controller will override validate() method to perform input validations. Validation error messages will be stored in response scope.
1. preload() method will be overridden to store preloaded data in the request scope.
1. populateBean() method will be overridden to bind request parameters to the bean object.
1. populateDTO() method will be called from populateBean() to populate common attributes createdBy, createdDate, modifiedBy, and modifiedDate.


 