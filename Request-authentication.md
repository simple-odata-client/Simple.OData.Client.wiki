Simple.Data OData adapter supports Basic and Windows authentication. To enable it you should pass to the initial Open method call an instance of ODataFeed instead of just a URL string. Here's the definition of ODataFeed class:  

<pre>
public class ODataFeed
{
    public string Url { get; set; }
    public string User { get; set; }
    public string Password { get; set; }
    public string Domain { get; set; }
    public bool IntegratedSecurity { get; set; }

    // constructor overloads omitted
}
</pre>

To connect to OData server with authentication pass an ODataFeed object with properly initialized fields. Here's an example of Basic authentication:  

<pre>
dynamic db = Database.Opener.Open(new ODataFeed
    {
        Url = "http://packages.nuget.org/v1/FeedService.svc/"),
        User = "john",
        Password = "Password123"
    });
</pre>

And here's Windows authentication example:  

<pre>
dynamic db = Database.Opener.Open(new ODataFeed
    {
        Url = "http://packages.nuget.org/v1/FeedService.svc/"),
        IntegratedSecurity = true
    });
</pre>
