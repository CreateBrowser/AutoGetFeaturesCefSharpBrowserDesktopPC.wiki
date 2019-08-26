> [cefsharp/CefSharp - Gitter](https://gitter.im/cefsharp/CefSharp)

```C#
  public CefReturnValue OnBeforeResourceLoad(IWebBrowser browserControl, IBrowser browser, IFrame frame, IRequest request, IRequestCallback callback)
    {
        var headers = request.Headers;
        headers["Custom-Header"] = "My Custom Header";
        request.Headers = headers;
        return CefReturnValue.Continue;

    }
```