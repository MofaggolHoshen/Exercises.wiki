### Web Server(TestServer with Localhost)

```C#
public class HttpBase
    {
        public HttpClient HttpClient { get; private set; }
        public TestServer TestServer { get; set; }

        public HttpBase()
        {
            // Arrange
            TestServer = new TestServer(new WebHostBuilder()
                .ConfigureAppConfiguration((hostingContext, config) =>
                {
                    config.AddJsonFile("appsettings.Test.json", optional: true, reloadOnChange: true);
                    config.AddJsonFile("appsettings.Development.json", optional: true, reloadOnChange: true);
                })
               .UseStartup<Startup>());
            HttpClient = TestServer.CreateClient();
            HttpClient.BaseAddress = new Uri(@"https://localhost:44303/api/");
            HttpClient.DefaultRequestHeaders.Add("key", "Value");
            HttpClient.DefaultRequestHeaders.Add("api-version", "1.0");
        }

    }
```

```C#
  using Microsoft.VisualStudio.TestTools.UnitTesting;
  using System.Collections.Generic;
  using System.Text;
  using System.Threading.Tasks;
  using System.Text.Json;
  using AbzAPI.Dtos.Person;
  using System.Net.Http;
  using Quipu.QpcGateWare.API.Test.Helper;
  using System;
  using System.Net.Http.Json;

    [TestClass]
    public class PersonTest : HttpBase
    {
        [TestMethod]
        public async Task GetPersonDetails()
        {
            var response = await HttpClient.GetAsync("persons/10001");
            var resStr = await response.Content.ReadAsStringAsync();
           // Person person = await response.Content.ReadFromJsonAsync<Person>();
        }
    }

```

### Attribute
```C#
 [TestMethod]
 public void Test_Int_Range_0_To_1()
 {
    var attribute = new RangeAttribute(0, 1) { ErrorMessage = "0: {0}, 1: {1}, 2: {2}" };

    int model = 2;
    var isValid = attribute.IsValid(model);
    var result = attribute.GetValidationResult(model, new ValidationContext(model));
            
 }
```