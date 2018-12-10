# Implementing Blob Message Support

MxReturnCode v1.5.32 now supports the recording errors as simple blob files. This is achieved by sending the error information as a string message to an Azure Service Bus queue monitored by an Azure Function App which has responsibility for writing the string to a blob. Implementation requires:

1. Creating Azure Resources - it is presumed you already have an Azure Subscription and resource group like resMxReturnCode. The following commands can be issued from the Portal's Cloud Shell: 

a. Initialise
````
az account set --subscription MxPackage
az group create --name resMxReturnCode --location "WestEurope"
````
b. ServiceBus queue
````
az servicebus namespace create  --name MxReturnCodeSBQ --location "WestEurope" --resource-group resMxReturnCode --sku Basic
az servicebus queue create --name mxlogmsg --namespace-name MxReturnCodeSBQ --resource-group resMxReturnCode --max-size 1024 
az servicebus queue authorization-rule create --namespace-name MxReturnCodeSBQ --resource-group resMxReturnCode --queue-name mxlogmsg --name authmxreturncodefnapp --rights Listen
az servicebus queue authorization-rule create --namespace-name MxReturnCodeSBQ --resource-group resMxReturnCode --queue-name mxlogmsg --name authmxreturncodecmdapp --rights Send
````
c. Create Storage account for the blobs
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

2. 



