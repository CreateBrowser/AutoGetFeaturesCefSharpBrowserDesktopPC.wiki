
<js>

var cefsharp;

if (!cefsharp)

    cefsharp = {};

if (!cefsharp.extension)
    cefsharp.extension = {};

(function () {
    cefsharp.extension.alert = function (text) {
        alert(text);
    };
})();


// Requires "contentSettings" permission

// chrome.contentSettings.fullscreen.set({ primaryPattern: "*://*.example.com/*", setting: "allow" });

</js>
