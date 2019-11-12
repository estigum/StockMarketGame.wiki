# Overview
Want to be able to cleanup the code.  One of the things I don't like is that all the code is in one directory.
## Directory Organization
* Applications - Only python file with main()
* Objects - These are objects such as order or user.
* Helpers - This are helper classes
* Managers - Things such as OrderManager. They manage something.
* UnitTests - This will contain sub directory for Objects, Helpers, and Managers.  We will have unit tests in each of those directories.
## File naming
* Applications - Get rid of any that say manager.  Example: SGBankManager should just be SGBank
* Go through all the objects, helpers, and managers to make sure they have the correct names.
## Object Conversion from Class to Namedtuple
* We should convert any object class that does not change to a class that derives from a Namedtuple.  This make sense because will not change the data.
## Other Improvements
* Each manager that has an OrderManager needs to load all fills and orders up.
* cleanup configuration.  Have already started this work.
* Need to improve test console so that I can really test application
* All the logic classes need to have unit tests.  Have not started working on this.
* Managers should really have minimal code.  Want to move this code into classes that have the functionality and that we can really test.