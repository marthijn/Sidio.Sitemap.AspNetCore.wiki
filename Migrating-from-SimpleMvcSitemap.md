As of 2024, the package [SimpleMvcSitemap](https://github.com/uhaciogullari/SimpleMvcSitemap) seems no longer maintained. This guide provides steps to migrate from that package to _Sidio.Sitemap.AspNetCore_.

# Prerequisite
Other than _SimpleMvcSitemap_, _Sidio.Sitemap.AspNetCore_ uses dependency injection to resolve the necessary services to generate sitemaps. Ensure the following dependencies are registered:
```csharp
builder.Services
    .AddHttpContextAccessor()
    .AddDefaultSitemapServices<HttpContextBaseUrlProvider>();
```

# Sitemap
```diff
public class SitemapController : Controller
{
    public ActionResult Index()
    {
        List<SitemapNode> nodes = new List<SitemapNode>
        {
            new SitemapNode(Url.Action("Index","Home")),
            new SitemapNode(Url.Action("About","Home")),
            //other nodes
        };

-       return new SitemapProvider().CreateSitemap(new SitemapModel(nodes));
+       return new SitemapResult(new Sitemap(nodes))
    }
}
```

# Sitemap index
```diff
List<SitemapIndexNode> sitemapIndexNodes = new List<SitemapIndexNode>
{
   new SitemapIndexNode(Url.Action("Categories","Sitemap")),
   new SitemapIndexNode(Url.Action("Products","Sitemap"))
};

-return new SitemapProvider().CreateSitemapIndex(new SitemapIndexModel(sitemapIndexNodes));
+return new SitemapResult(new SitemapIndex(sitemapIndexNodes));
```

## Dynamic data
_Not supported_

# Extensions
## Images
_todo_

## Videos
_todo_

## News
_todo_

## Alternative language pages
_Not supported_

# XSL Style Sheets
A stylesheet can be provided by using:
```csharp
var sitemap = new Sitemap(nodes, "my-stylesheet.xslt");
```

# Custom base URL
_todo_