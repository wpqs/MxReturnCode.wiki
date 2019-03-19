### Adding MxReturnCode to your project (TargetApp)

1. For each project that uses MxReturnCode create a class for defining your MxMessages, for example 
```
public static class MxMsgs
{
public const string SupportedCultures = "en;fr-FR;";      //must end with ;

//Messages
public const string MxMsgNotFound = "MxMsgNotFound"; //"Message not found. Coding defect. Please report this problem" 

//Warnings - must start with text 'Warning'

//Errors 
public const string MxErrTest = "MxErrTest"; //"Error test. Coding defect. Please report this problem"

}

//Whilst you should try to avoid duplicating error code values in your code base, doing so doesn't break anything. The following conventions may help:
//  each assembly starts with a new million value; ReturnCodeApp=1yyxxww, ReturnCodeTest=1yyxxww, Last=9yyxxww (>10 assemblies then add an extra digit to error code, but this shouldn't happen too often)
//  each class starts with a new ten thousand value; Program=z01xxww, Detail=z02xxww,  Last=z99xxww (>100 classes in assembly then restart with next available assembly number, but this shouldn't happen in well structured code) 
//  each method starts with a new hundred value; main=zyy01ww, Process=zyy02ww, Last=zyy99ww (>100 methods in class then restart with next available class number, but this shouldn't happen in well structured code)
//  each error starts with a new unit value; error1=zyyxx01, error2=zyyxx02, Last=zyyxx99 (>100 errors in method then restart with next available method number, but this shouldn't happen in well structured code)


public static class ErrorCodeList
{
   public const int WebAppIndexFirst = 3500101; //first error code in class Fitterwork.UI.WebApp.Pages.Index.cshtml.cs

}
```
2. Add a string for each additional message you create in your project following the convention of MxMsgNotFound or MxErrTest. If you intend to publish your package then choose a prefix that is likely to be unique rather than Mx.

3. For each of your projects that will display user messages create a resource file for each of the cultures you want to support (see UserMsg.SupportedCultures and steps 7 and 8 below) 

4. Add strings for each user message defined in UserMsg to each of the resources files you have created. User error messages should follow the convention - first sentence=summary. last sentence=action. [rest]=detail (full stop + space after summary and details, but not after action. 

5. When publishing a package with User Messages provide a copy of the associated MxMsgs class in the project's Wiki so people using your package know what strings they need to provide in their resources files. For example, anyone using MxResult knows they need to provide resource strings for "MxMsgNotFound" and "MxErrTest" as well as having a suggestion for their values.

6. Set TargetApp project Properties (Solution Explorer, select Project, right click | Properties)
* Package - must set Neutral Language as English
* Product - used as the name of the Azure container for storing error messages - see [Implementation of Blob Messages](https://github.com/wpqs/MxReturnCode/wiki/Implementation-Blob-Messages#set-product-name-for-your-application)
 ```
Set Assembly Neutral Language = English
Package Version 1.0.0
Assembly Version 1.0.0.0
File Version 1.0.0.0
```
* Resources - Create Resources.resx (MUST BE EXACT NAME)

7. Add Resource Strings to TargetApp Resources.resx (or any other Project that will display UserMsg)
* Open Resources.resx and add string (code | value | note) for each User Error code string in UserMsg.cs with at least the following
```
MxMsgNotFound | Error information not found. Coding defect. Please report this problem | note
MxErrTest | Error test. Coding defect. Please report this problem | note
```

8. Create additional resource files to TargetApp for each culture in SupportedCultures
* Create file - Solution Explorer, select Project, select Properties - right-click | Add - New Item, Resources File 
* Name file as Resources.fr-FR.resx (MUST BE EXACT NAME - Resources)
* Open Resources.fr-FR.resx and add resource strings for each User Error code string in UserMsg.cs
```
MxMsgNotFound | Informations d'erreur non trouvées. Défaut de codage. S'il vous plaît signaler ce problème | note
MxErrTest | Test d'erreur Défaut de codage. S'il vous plaît signaler ce problème | note
```
9.  Initialise MxUserMsg at the entry point of your program or in Startup (at least sometime before you display a UserMessage) and create MxReturnCode at start of each method, function, or Controller Action. Increment your MxReturnCode variable after calls to other methods either in TargetApp or in class libraries (either in same Solution or packages) and finally return it as the last statement.

**For a command line app**
```
using System.Reflection;

class Program
{
static int Main(string[] args)
{
    MxReturnCode<int> rc = new MxReturnCode<int>(string.Format("{0} v{1}", "ReturnCodeApp()", GetVersion()), 1, "defects@ovaryvis.org");  
    MxUserMsg.Init(Assembly.GetExecutingAssembly(), UserMsg.SupportedCultures);
  
    rc += AddFunction(99, 101);
    if (rc.IsError())
        log(rc.GetErrorTechMsg());
    else
    {
        rc += GetFurtherResult();
    }
    if (rc.IsError())
        Console.WriteLine(rc.GetErrorUserMsg());
    else
        Console.WriteLine(rc.GetResult());
    return rc.GetResult();
}

public MxReturnCode<int> AddFunction(int a, int b)
{
    MxReturnCode<int> rc = new MxReturnCode<int>("AddFunction()", -1);
    if ((a > b) || (b > 200))
        rc.SetError(2010301, MxError.Source.Param, "bad data", UserMsg.MxErrTest);
    else
        rc.SetResult(a + b);
    return rc;
}

public static string GetVersion()
{
    string rc = "[not set}";

    var ver = typeof(Program)?.GetTypeInfo()?.Assembly?.GetCustomAttribute<AssemblyFileVersionAttribute>()?.Version;
    if (ver != null)
        rc = ver;
    return rc;
}
}
```
Note: This implements the good practice of each method testing parameters upon entry and having just one return statement. 

**For a ASP.NET Core Web App with [Blob Messages](https://github.com/wpqs/MxReturnCode/wiki/Implementation-Blob-Messages)**

```
//Startup.cs

   public static readonly String WebAppVersion =  typeof(Startup)?.GetTypeInfo()?.Assembly?.GetCustomAttribute<AssemblyFileVersionAttribute>()?.Version;
   public static readonly string WebAppName = typeof(Startup)?.GetTypeInfo()?.Assembly?.GetName().Name ?? "[not set]";

   public static string GetVersion()
   {
      string rc = "[not set}";

      var ver = Assembly.GetExecutingAssembly()?.GetCustomAttribute<AssemblyFileVersionAttribute>()?.Version;
      if (ver != null)
        rc = ver;
      return rc;
   }

        // This method gets called by the runtime. Use this method to add services to the container.
   public void ConfigureServices(IServiceCollection services)
   {
      MxReturnCode<bool> rc = new MxReturnCode<bool>($"MxIdentity.UI.WebApp() v{GetVersion()}");

      rc.Init(Assembly.GetExecutingAssembly(), "admin@imageqc.com", null,
                Configuration?.GetConnectionString("AzureWebJobsServiceBus"), Configuration?["MxLogMsg:AzureServiceBusQueueName"], MxMsgs.SupportedCultures);

           . . .
  }
```

### NOTES:
* You must add a string to your resources files for MxMsgNotFound and format its value like a User error message - i.e. "Message not found. Error messages not correctly setup. Please report this problem"
  * three or more sentences: first sentence is summary of problem; last sentence is suggested action for user; middle sentence(s) contain more details about the probem
  * do not add fullstop after final sentence

* You must support 'en' and set your project's Assembly Neutral Language as 'en' (English without any qualifying culture like GB, US). 

* The resource file to support 'en' must be called 'Resources.resx' and the resource files to support other cultures must have the name of the culture in the name, for example 'Resources.fr-FR.resx'. To ensure the correct locations of these resource files select the Properties folder of the project (as shown in Solution Explorer), right click | Add new item - Resources File.

* The optional parameter defects@ovaryvis.org is the email address which will receive any defect reports. It is stored in a static so only needs to be defined once. In the case of a WebApp best done in Startup

* Methods in the calling tree create MxReturnCode in the same way as main. Typically the deepest methods calls SetResult() which in turn calls SetSuccess()
	
* IsSuccess() returns true if IsError() returns false - i.e. _errorCode != NoError or 0 

* If there is no error in a submethod then IsContinue() sets _errorCode = UnknownError even if SetSuccess() not called. This means you can get the result of the submethod and then continue with further processing that eventaully calls SetResult. 

 
