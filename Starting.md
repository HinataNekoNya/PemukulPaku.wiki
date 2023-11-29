# **Spinning Up the Server**

## **Prerequisites**

* Reading comprehension
* GitHub account
* [.NET 6 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-6.0.408-windows-x64-installer)
* [MongoDB](https://www.mongodb.com/try/download/community)

## **Before Starting the Server**

1. Download the latest artifact from [here](https://github.com/HinataNekoNya/PemukulPaku/actions).
2. Extract the downloaded artifact.
3. Put your extracted resources in the Resources directory.

├───Resources     
│ &thinsp; &thinsp; &thinsp; &thinsp;└───ExcelOutputAsset    

## **Starting the Server**

1. Run PemukulPaku.exe

## **Connecting to the Server**

1. Choose the proxy you wanna use (mitmproxy/Fiddler reccomended)
2. Use one of the below script for the proxy configuration:
    - [mitmproxy](https://gist.github.com/rafi1212122/5cc76297d6cf6396de5fc572d1e55812#file-proxy-py) ([mirror](https://gist.github.com/HinataNekoNya/1e4743cdb23e20e9cea4c9190d28ad8a))
    - Fiddler

```import System;
import System.Windows.Forms;
import Fiddler;
import System.Text.RegularExpressions;
class Handlers
{
    static function OnBeforeRequest(oS: Session) {
        if(oS.host.EndsWith(".yuanshen.com") || oS.host.EndsWith(".hoyoverse.com") || oS.host.EndsWith(".starrails.com") || oS.host.EndsWith(".bhsr.com") || oS.host.EndsWith(".kurogame.com") || oS.host.EndsWith(".zenlesszonezero.com") || oS.host.EndsWith(".g3.proletariat.com") || oS.host.EndsWith("west.honkaiimpact3.com") || oS.host.EndsWith("westglobal01.honkaiimpact3.com") || oS.host.EndsWith(".os.honkaiimpact3.com") || oS.host.EndsWith("overseas01-appsflyer-report.honkaiimpact3.com") || oS.host.EndsWith(".mihoyo.com")) {
            oS.host = "localhost";
        }
    }
};```