MxReturnCode v1.5.32 (and later versions) support the recording errors as simple blob files. This is achieved by sending the error information as a string message to an Azure Service Bus queue monitored by an Azure Function App which has responsibility for writing the string to a blob. If you want to make use of this feature then implement the following.

### Creating Azure Resources
The following commands can be issued from the Portal's Cloud Shell: 

a. Initialise - create your own subscription and resource group or use existing ones
````
az account set --subscription MxPackage
az group create --name resMxReturnCode --location "WestEurope"
````
b. Create ServiceBus queue - you will need to use your own unique name in place of MxReturnCodeSBQ 
````
az servicebus namespace create  --name MxReturnCodeSBQ --location "WestEurope" --resource-group resMxReturnCode --sku Basic
az servicebus queue create --name mxlogmsg --namespace-name MxReturnCodeSBQ --resource-group resMxReturnCode --max-size 1024 
az servicebus queue authorization-rule create --namespace-name MxReturnCodeSBQ --resource-group resMxReturnCode --queue-name mxlogmsg --name authmxreturncodefnapp --rights Listen
az servicebus queue authorization-rule create --namespace-name MxReturnCodeSBQ --resource-group resMxReturnCode --queue-name mxlogmsg --name authmxreturncodecmdapp --rights Send
````
c. Create Storage account for the blobs - you will need to use your own unique name in place of mxreturncodestorageac
````
az storage account create --name mxreturncodestorageac --resource-group resMxReturnCode --location "WestEurope" --sku Standard_LRS
````
d. Create Azure Function App - NNN is Primary connection string for FnApp Service Bus Queue Listen with EntityPath=mxlogmsg removed from the primaryConnectionString 
````
az functionapp create --name MxReturnCodeFnApp --resource-group resMxReturnCode --storage-account  mxreturncodestorageac --consumption-plan-location westeurope 
az functionapp config appsettings set --name MxReturnCodeFnApp --resource-group resMxReturnCode --settings 'AzureServiceBusQueueName=mxlogmsg'
az functionapp config appsettings set --name MxReturnCodeFnApp --resource-group resMxReturnCode --settings 'AzureWebJobsServiceBus=NNN'
az functionapp config appsettings set --name MxReturnCodeFnApp --resource-group resMxReturnCode --settings 'LogDirectories=mxreturncodeapp'
az functionapp config appsettings set --name MxReturnCodeFnApp --resource-group resMxReturnCode --settings 'LogDeleteAfterDays=30'
```` 
### Set Product Name for your Application

Select project (WebApp, CmdApp, etc) right click | Properties - Package
```` 
Product=MyAppName
```` 
Note: MyAppName is the name of the directory for your log messages. It must be included in your MxReturnCodeFnApp setting  "LogDirectories". It will be converted to lowercase, truncated to 63 characters, and any characters not in the range a-z or numeric or dash (-) will be replaced with a dash. Further if the first character is a dash it will be replaced with 0 (zero) and if there are two sequential dashes they will be replaced by dash x (-x).

### Set Package Version for your Application (supported > v1.6.30)

Select project (WebApp, CmdApp, etc) right click | Properties - Package
```` 
Package version=1.0.0
```` 
Note: The Package version name should only contain numerics (0-9) separated by dots (max length=32). Every log written to the directory for your application's log messages is given a filename formed from the Package version name, a '\' character and a string formed from current date-time-GUID. In this way your logs will be organised into subfolders by your application's Package version number (which has 'v' prepended and dots replaced with dashes).

### Configuration for your Application

MMM is Primary connection string for FnApp Service Bus Queue Send with EntityPath=mxlogmsg removed from the primaryConnectionString

````
ConnectionStrings:
  "AzureWebJobsServiceBus": "MMM"
Application settings:
  "MxLogMsg:AzureServiceBusQueueName": "mxlogmsg"

````
Add the above settings to appsettings.json (localhost) and Azure WebApp application settings

### Setup for your Application 
Also see [Implementation General](https://github.com/wpqs/MxReturnCode/wiki/Implementation-General)

a. Define the name of the container for storing messages (same as you set for LogDirectories when configuring the Azure Function App)
````
select project, right-click | Properties - Product = MxReturncodeApp
````
b. Install Packages
````
Install-Package Microsoft.Extensions.Configuration -Version 2.1.1 
Install-Package Microsoft.Extensions.Configuration.Json -Version 2.1.1
Install-Package Microsoft.Extensions.Configuration.UserSecrets -Version 2.1.1 
````
c. Initialise MxReturnCode
````
MxReturnCode<int> rc = new MxReturnCode<int>(string.Format("{0} v{1}", "ReturnCodeApp()", GetVersion()), 1);    

var config = new ConfigurationBuilder().SetBasePath(Directory.GetCurrentDirectory()).AddJsonFile("appsettings.json").AddUserSecrets<Program>().Build();

rc.Init(Assembly.GetExecutingAssembly(), "willl@abc.com", null, 
                config?["ConnectionStrings:AzureWebJobsServiceBus"], 
                config?["MxLogMsg:AzureServiceBusQueueName"], UserMsg.SupportedCultures);

````

d. Apply Application Settings

* see [Configuration for your Application](https://github.com/wpqs/MxReturnCode/wiki/Implementation-Blob-Messages#configuration-for-your-application)
### Deploy MxReturnCodeFnApp

a. Download the latest [MxReturnCodeFnApp-vx.x.x.zip](https://github.com/wpqs/MxReturnCode/tree/master/distribution) to your PC and then upload the file to the cloud drive associated with your account (use download/upload button in Azure Portal Cmd shell)

b. Issue the following command from the Portal's Cloud Shell:
````
az functionapp deployment source config-zip --resource-group resMxReturnCode --name MxReturnCodeFnApp --src 'MxReturnCodeFnApp-vx.x..x.zip'
````
c. Setup your MxReturnCodeFnApp
````
    "AzureWebJobsStorage": "BBB",
    "AzureWebJobsServiceBus": "NNN",
    "AzureServiceBusQueueName": "mxlogmsg",
    "LogDirectories": "myappname",
    "LogDeleteAfterDays": "30"
````
Note: If your MxReturnFnApp supports more than one application then separate the product names with a semicolon. For example "mxreturncodeapp;mxidentity;myappname"

d. Test

1. Generate an error message that generates an email report
2. Read the email and get the reference
3. Use a tool like Azure Explorer to examine the contents of your Azure Storage Account (BBB)
4. Find the reference and examine the message






