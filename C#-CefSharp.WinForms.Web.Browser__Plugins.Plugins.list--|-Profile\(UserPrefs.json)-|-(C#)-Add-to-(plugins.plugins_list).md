
## @ UserPrefs.json 

```json
          C:\Users\ <User> \.AppPathProfileUserDataCefSharp\UserPrefs.json


{"plugins":{"plugins_list":[

{"Description":"VLC Player Web Plugin","Name":"VLC Web Plugin","Path":"C:\\Program Files (x86)\\VideoLAN\\VLC\\npvlc.dll","Version":"3.0.3"},
{"Description":"Widevine Content Decryption Module","Name":"WidevineCdm","Path":".\\WidevineCdm\\widevinecdm.dll","Version":"4.10.1303.2"},
{"Description":"Widevine Content Decryption Module - widevinecdmadapter.dll","Name":"WidevineCdm Web Adapter","Path":".\\WidevineCdm\\widevinecdmadapter.dll","Version":"1.4.9.1088"}

]},
```



---

### @ Plugins.Plugins_list

###### **New.Get.14.Create.Browser.User.Example.Auto.CefSharp.Web.Browser.Version.73.1.130_73.0.3683.75__Other-2019-07-07__Default.sln.zip**
```C#

#region
string error;
Cef.UIThreadTaskFactory.StartNew(delegate
                {
                    ChromiumWebBrowser.RequestContext.SetPreference("plugins.plugins_list", new List<object> {
                     new WebPluginInfo(name: "VLC Web Plugin", description: "VLC Player Web Plugin", path: @"C:\Program Files (x86)\VideoLAN\VLC\npvlc.dll", version: "3.0.3"),
                     new WebPluginInfo(name: "WidevineCdm", description: "Widevine Content Decryption Module", path: @".\WidevineCdm\widevinecdm.dll", version: "4.10.1303.2"),
                     new WebPluginInfo(name: "WidevineCdm Web Adapter", description: "Widevine Content Decryption Module - widevinecdmadapter.dll", path: @".\WidevineCdm\widevinecdmadapter.dll", version: "1.4.9.1088")

                        }, out error); //  List (".....",".........") }, out error);
 });

  #endregion

```

```PHP
[C# CefSharp.WinForms.Web.Browser__Plugins.Plugins.list  | Profile\(UserPrefs.json) | (C#) Add to (plugins.plugins_list)]
```
