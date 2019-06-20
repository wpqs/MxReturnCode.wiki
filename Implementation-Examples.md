# Basic Use

```
public class CmdLineParams
{
   public MxReturnCode<string> Initialise(string[] args)
   {
      MxReturnCode<string>rc = new MxReturnCode<string>("CmdLineParams.Initialise");
      if ((args == null) || (args.Length < 1))
         rc.SetError(2010101, MxError.Source.Param, $"args.Length={args?.Length ?? -1}", "MxErrTest");
      else
         rc.SetResult("ok");
      return rc;
   }
}

static async Task<int> Main(string[] args)
{
   MxReturnCode<int> rc = new MxReturnCode<int>("MxDotNetUtilsCmdApp v1.0.30.0", -1);
   rc.Init(Assembly.GetExecutingAssembly(), "admin@imageqc.com", MxMsgs.SupportedCultures);

   Console.WriteLine($""MxDotNetUtilsCmdApp v1.0.30.0".{Environment.NewLine}");

   var cmdLineParams = new CmdLineParamsApp();
   var ret = cmdLineParams.Initialise(args);     //invoke this method to process args and return result or error
   rc += ret;
   if (ret.IsError(true))
   {
      Console.WriteLine(rc.GetErrorUserMsg());
      Console.WriteLine(rc.GetErrorTechMsg());
      Console.WriteLine(rc.GetLog()); 
   }
   else
   {
      Console.WriteLine(ret.GetResult());
      rc.SetResult(0);
   }
   Console.WriteLine(rc.GetResult());
   return rc.GetResult();
}

``` 
### Output - success, cmdLineParams.Initialise(args)
```   
MxDotNetUtilsCmdApp v1.0.30.0.

ok
0
```   
### Output - error, cmdLineParams.Initialise(null)
```   
MxDotNetUtilsCmdApp v1.0.30.0.

error 2010101: Error test. Coding defect. Please report this problem.
error 2010101-param: args.Length=-1
MxDotNetUtilsCmdApp v1.0.30.0 start | CmdLineParams.Initialise start | CmdLineParams.Initialise error 2010101-param: args.Length=-1
-1
```   
 
### Notes:
1. CmdLineParams.Initialise() - MxReturnCode ctor: 
   1. "CmdLineParams.Initialise" is class name and method name
   2. "nok" is the default result - i.e. what rc.GetResult() returns if rc.SetResult is not invoked
2. CmdLineParams.Initialise() - SetError:
   1. 2010101 is a unique error code - see MxMsgs.cs for its format
   2. MxError.Source.Param is the type of error - bad params
   3. $"args.Length={args?.Length ?? -1}" is what is reported by GetErrorTechMsg()
   4. "MxErrTest" is the name of the resource key whose value is reported by GetErrorUserMsg()
3. Main() - MxReturnCode ctor
   1.  "MxDotNetUtilsCmdApp v1.0.30.0" is product name and version as set in properties | package
   2. -1 is  the default result - i.e. what rc.GetResult() returns if rc.SetResult is not invoked
4. Main() - processing value returned by cmdLineParams.Initialise(null);
   1.  rc += ret updates the MxReturnCode variable in Main (rc) with the results of the call to cmdLineParams.Initialise(). Two variables are needed because the type of the MxReturnCode variable returned by cmdLineParams.Initialise() is a string whereas the type of the MxReturnCode variable for Main is an integer. If they were the same type then you could simplify the call - rc += cmdLineParams.Initialise(null).
   2.  IsError(true) means the failure of Initialise() to invoke SetResult is considered an error, where as IsError(false) will ignore this condition (which can be useful in nested methods)
   3. rc.GetErrorUserMsg() displays something meaningful to the user, possibly in their own language like French
   4. rc.GetErrorTechMsg() displays something meaningful to the developer always in his/her language (English)
   5. rc.GetLog() displays the log (see Output - error). The '|' characters represent places for newlines.


      