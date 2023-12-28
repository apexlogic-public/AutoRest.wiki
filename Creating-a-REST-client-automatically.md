Using AutoREST, you can create a client using only the right C# interface.

First, create an interface, and make sure that the server implements it as well:

```csharp
[RestApi("api/sample")]
public interface ISampleApi
{
    string ToUpper(string value);      
}
```

Next, Use the `Implement` class to create a dynamic class based on your service interface:

```csharp
var api = Implement<ISampleApi>.LikeThis(RestApiCallHandler, RestApiEventCreator);
```

`RestApiCallHandler` and `RestApiEventCreator` are not yet defined. These are two special methods, a "method call handler" and an "event creator". If no special needs are present, these can use predefined boilerplate methods from the `ApexLogic.AutoREST.Utils.ClientUtils` class. You will also need a `System.Net.HttpClient` to handle the communication. Putting it all together might look something like this:

```csharp
public class RestApi
{
    private const string HOST = "https://localhost:8000";

    public ISampleApi SampleApi { get; }

    private HttpClient _client;

    public RestApi()
    {
        _client = new HttpClient();

        SampleApi = Implement<ISampleApi>.LikeThis(RestApiCallHandler, RestApiEventCreator);
    }

    private static ServerSideEvent RestApiEventCreator(string method)
    {
        return ClientUtils.RestApiEventCreator(HOST , method);
    }

    private static object RestApiCallHandler(ApiCallArguments args)
    {
        args.Host = HOST ;
        return ClientUtils.RestApiCallHandler(args, _client);
    }
}
```

