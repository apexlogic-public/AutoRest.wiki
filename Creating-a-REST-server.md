After building and referencing *ApexLogic.AutoREST.dll*, define a public interface. Use the `RestApiAttribute` to set path:

```csharp
[RestApi("api/sample")]
public interface ISampleApi
{
    string ToUpper(string value);      
}
```

Next, implement the interface:

```csharp
public class SampleService : ISampleApi
{
    public string ToUpper(string value)
    {          
        return value.ToUpper();
    }
}
```

Finally, create a server and register you created service:

```csharp
public static void Main(string[] args)
{
    RestApiServer server = new RestApiServer();
    server.Init("https://localhost:8000/");

    SampleService service = new SampleService();
    server.Register(service);
}
```

And that's it! By default, routing involves the host address, the service path and the C# method's name in lowercase. Parameters are likewise submitted as query parameters, in lowercase. Check out the created API on the following address: https://localhost:8000/api/sample/toupper?value=MAKEMELOWERCASE