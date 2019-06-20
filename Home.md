## Welcome to MxReturnCode

[Licence](https://github.com/wpqs/MxReturnCode/wiki/Licence)

### Background
MxReturnCode aims to support the testing of return codes as an alternative to relying on the throwing of exceptions. It also supports the idea of providing separate error messages for technical people and users. Technical error messages are typically recorded in logs where as user error message are displayed in the user interface. 

* A good user error message gives in the user's own language: 
  * unique identifier for the error (error code 1234)
  * summary of the problem (cannot connect to server)
  * type of error (program defect, user mistake, service not available, etc),
  * what to do next (try again later)
* A good technical error message will give enough information to identify the line code where the error originated as well as associated information like data values. It will also give information about the calling tree.

In addition to supporting user error messages in different languages, MxReturnCode also supports more general UserMessages in a user's own language - see MxUserMsg. MxReturnCode was initially developed for console or desktop apps, but can also be used in WebApps

### Implementation Details
 
* [General](https://github.com/wpqs/MxReturnCode/wiki/Implementation-General)
* [Use in your code](https://github.com/wpqs/MxReturnCode/wiki/Implementation-Use-in-your-code) - examples
* [Blob Messages](https://github.com/wpqs/MxReturnCode/wiki/Implementation-Blob-Messages)

### Public Release Details

Note this project is still at an experimental stage

* [v1.3.1 25 July 2018](https://github.com/wpqs/MxReturnCode/wiki/Release-v1.3.1)
* [v1.4.30 3 Sept 2018](https://github.com/wpqs/MxReturnCode/wiki/Release-v1.4.30)
* [v1.5.32 10 Dec 2018](https://github.com/wpqs/MxReturnCode/wiki/Release-v1.5.32)
* [v1.6.30 18 Jun 2019](https://github.com/wpqs/MxReturnCode/wiki/Release-v1.6.30)

