While creating a client using the `Implement` class in fully automated, the `RestApiCallHandler` and `RestApiEventCreator` delegates are supplied externally. The reasoning behind this is that `Implement` only creates a boilerplate code for a dynamic class and the methods as per the implemented inferface, controlling the nuances of communication is up to user code. `ApexLogic.AutoREST.Utils.ClientUtils` contains default methods for that but if special needs arise the automatic client class can be nearly fully customized.

For example, if you have an ASP.NET project, you might want to handle the REST API calls on the client-side, e.g. using the browser and Javascript. With the default method, that is not possible as the default method uses the `HttpClient `class for communication and with that, the API calls would run on the server side. However, by writing a custom `RestApiCallHandler` method, we can modify the behaviour of the client to suit our needs.

As always, let's start by defining our API interface:

```CSharp
[RestApi("api/sample")]
public interface ISampleApi
{
    string ToUpper(string value);      
}
```

Next, create our client class:

```CSharp
public class Client
{
    private const string HOST = "http://localhost:19000";
    public ISampleApi SampleApi { get; }

    public Client()
    {
        SampleApi = Implement<IRestService>.LikeThis(RestApiCallHandler, RestApiEventCreator);
    }
}
```

Modifying our client class to have some way to make JS method calls is needed. For our example, an instance of the `Microsoft.JSInterop.IJSRuntime` interface will be used.

```CSharp
public class Client
{
    private const string HOST = "http://localhost:19000";
    private IJSRuntime _runtime;

    public ISampleApi SampleApi { get; }

    public Client(IJSRuntime runtime)
    {
        _runtime = runtime;
        SampleApi = Implement<ISampleApi>.LikeThis(RestApiCallHandler, RestApiEventCreator);
    }
}
```

Now that we have a way to access Javascript in the browser, let's think about ho we would make API calls. With JS, you can use the `XMLHttpRequest` type to make HTTP calls (while the name implies it, it's not exclusively XML-based, the request and response can be any data format). For a simple script, let's create a method that takes a HTTP verb, a url and an optional request body as parameters and return the request response:

```Javascript
function makeCall(verb, url, body)
{
    var xhttp = new XMLHttpRequest();
    xhttp.open(verb, url, false);
    if (body !== undefined && body !== null)
    {
        xhttp.send(body);
    }
    else
    {
        xhttp.send();
    }
    return { StatusCode: xhttp.status, Content: xhttp.responseText }
}
```

Notice, how the function returns an object instead of just the response. That's for error handling mostly. If we create a data type on the C# code side that matches the returned object, the IJSRuntime object will deserialize the object automatically:

```CSharp
public struct XmlHttpResponse
{
    public int StatusCode { get; set; }
    public string Content { get; set; }
}
```

Now, we can create our method call handler. Simply get a route/url, get the verb and request body and call our `makeCall` JS function using the `IJSRuntime` instance. Luckily most of the required data is already present in the `ApiCallArguments` parameter. Handling exceptions and server error codes might be optional, but is good practice.

```CSharp
private object RestApiCallHandler(ApiCallArguments args)
{
    args.Host = HOST;

    string route = ClientUtils.GetRoute(2);
    string url = args.Host + route + ClientUtils.GetQuery(args.Parameters);

    Task<XmlHttpResponse> task = _runtime.InvokeAsync<XmlHttpResponse>("makeCall", args.Verb.ToString("g"), url, args.RequestBody).AsTask();


    task.Wait();
    string response = task.Result.Content;

    object result = null;

    switch ((HttpStatusCode)task.Result.StatusCode)
    {
        case HttpStatusCode.OK:
            {
                if (!args.ReturnType.Equals(typeof(void)))
                {
                    result = JsonConvert.DeserializeObject(response, args.ReturnType);
                }
                return result;
            }
        case HttpStatusCode.InternalServerError:
            {
                string exceptionClass = JObject.Parse(response)["ClassName"].ToString();
                throw (Exception)JsonConvert.DeserializeObject(response, Type.GetType(exceptionClass));
            }
        case HttpStatusCode.NotFound:
            throw new MissingMethodException($"Could not find endpoint \"{args.Host}{route}\"!");
        default:
            throw new InvalidOperationException($"REST api returned status code {task.Result.StatusCode}");
    }
}
```

---

Putting the entire code together:

```CSharp
public class Client
{
    public struct XmlHttpResponse
    {
        public int StatusCode { get; set; }
        public string Content { get; set; }
    }

    private const string HOST = "http://localhost:19000";

    private IJSRuntime _runtime;

    public IRestService SampleApi { get; }

    public Client(IJSRuntime runtime)
    {
        _runtime = runtime;
        SampleApi = Implement<IRestService>.LikeThis(RestApiCallHandler, RestApiEventCreator);
    }

    private ServerSideEvent RestApiEventCreator(string method)
    {
        return null;
    }

    private object RestApiCallHandler(ApiCallArguments args)
    {
        args.Host = HOST;

        string route = ClientUtils.GetRoute(2);
        string url = args.Host + route + ClientUtils.GetQuery(args.Parameters);

        Task<XmlHttpResponse> task = _runtime.InvokeAsync<XmlHttpResponse>("makeCall", args.Verb.ToString("g"), url, args.RequestBody).AsTask();


        task.Wait();
        string response = task.Result.Content;

        object result = null;

        switch ((HttpStatusCode)task.Result.StatusCode)
        {
            case HttpStatusCode.OK:
                {
                    if (!args.ReturnType.Equals(typeof(void)))
                    {
                        result = JsonConvert.DeserializeObject(response, args.ReturnType);
                    }
                    return result;
                }
            case HttpStatusCode.InternalServerError:
                {
                    string exceptionClass = JObject.Parse(response)["ClassName"].ToString();
                    throw (Exception)JsonConvert.DeserializeObject(response, Type.GetType(exceptionClass));
                }
            case HttpStatusCode.NotFound:
                throw new MissingMethodException($"Could not find endpoint \"{args.Host}{route}\"!");
            default:
                throw new InvalidOperationException($"REST api returned status code {task.Result.StatusCode}");
        }

    }
}
```
