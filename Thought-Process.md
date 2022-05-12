### DI with Console 

```C#
private ServiceProvider ServiceCollections()
{
   var Configuration = new ConfigurationBuilder()
                    .AddJsonFile("appsettings.Env.json", optional: true, reloadOnChange: true)
                    .AddEnvironmentVariables()
                   // .AddCommandLine(args)
                    .Build();


    var serviceProvider = new ServiceCollection()
           .AddTransient<TwOneService>()
           .AddScoped<StartupService>()
           .AddSingleton<IConfiguration>(Configuration)
           //.AddHttpContextAccessor()
          .AddTransient<IHttpContextAccessor>((sp) =>
           {
               IHttpContextAccessor httpContextAccessor = new HttpContextAccessor();
               httpContextAccessor.HttpContext = new DefaultHttpContext();
               httpContextAccessor.HttpContext.Request.Headers.Add("key", "BlaBla");
               return httpContextAccessor;
           })
          //.AddHttpClient()
           .AddLogging()
           .BuildServiceProvider();

    return serviceProvider;
}
```
#### DI Container
Read more about DI container [here](https://stackoverflow.com/questions/62489732/blazor-which-is-better-inject-or-cascading-value/62502222#62502222)

### Rest API File Upload

```C#
[HttpPost("file")]
public async Task<IActionResult> Upload([FromForm]DocumentDto documentDto)
 {
    return Ok();
 }
```
```C#
public class DocumentDto
 {
    public Guid Id { get; set; }
    public string FileName { get; set; }
    public IFormFile File { get; set; }
 }
```
Postman Request:

Header should be 'Content-Type : multipart/form-data'.
![Postman request](https://github.com/MofaggolHoshen/Exercises/blob/master/Pictures/FileUploadPostmanRequest.png)

### Read Class Property
#### Fields

```c#
// Specifies the class.
        Type t = typeof(System.IO.BufferedStream);
        Console.WriteLine("Listing all the members (public and non public) of the {0} type", t);

        // Lists static fields first.
        FieldInfo[] fi = t.GetFields(BindingFlags.Static |
            BindingFlags.NonPublic | BindingFlags.Public);
```
#### Reflect 
Read more about reflect [here ](https://docs.microsoft.com/en-us/dotnet/framework/reflection-and-codedom/viewing-type-information)

### DDL with AJAX Call
```JavaScript
<script type="text/javascript">

$(document).ready(function () {

   $("#jBranch").on("change", function () {
          
     var selectedVlue = $(this).val();
     if(selectedVlue)
         {
	   $.ajax({
		url: ROOT +"branch/"+ id,
		type: 'GET',
		dataType: "json",
		success: function(results)
                       {
			 var options = '<option>@SharedLocalizer["PleaseSelectText"]</option>';
			 $.each(results, function(i, result)
                          {
                             var option = '<option value="'+result.id+'"';

                            if(@Model.DepartmentId === result.id)
                               option += 'selected="selected"';

                            option +='>'+ result.name+'</option>';

                            options += option;
			 });
				   $("#jDt").html(options);
		     }
		 }); 
            }else{
                var options = '<option>@SharedLocalizer["PleaseSelectText"]</option>';
                $("#jDt").html(options);
            }
	});
    });

</script>
```

### [Open VS Code from CLI](https://github.com/MofaggolHoshen/Exercises/tree/master/ThinkThrough/VSCodeTricsTrips#open-vs-code-from-cli)
### [Nuget package debug](https://github.com/MofaggolHoshen/Exercises/blob/master/ThinkThrough/DebugNuGet/DebugNuGet.md)
