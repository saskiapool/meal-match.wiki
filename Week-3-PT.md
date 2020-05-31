## Homework

#### Technical research

**How does deep linking between apps work?**  
Deep linking is jumping from one app to another. For example, in my feature you have to select who is going to pay the bill. When you have chosen who is going to pay and you click on the button of your choice, you have to be redirected to another app (banking app) so you can pay your bill.  
There are two kinds of deep links:  
* default  
When a person already has the app installed, it will work fine, but if the person does not have the app installed on their device, it will cost an error. 
* deferred  
When a person does not already have the app installed on the device their using, he or she will be send directly to the app or play store to download the not yet installed app.

There exist some deep link creator, but you will probably be done with those soon, because they often create errors and you do not want to do that to your app user.

However, there is a universal link solution. You can do this by using a JSON file. Sadly this way only works for safari and google chrome. 

Deep links look like this: `appname://path/to/location`.  There is a guide on how to enable universal links on IOS. To see this guide [click here](https://developer.apple.com/documentation/uikit/inter-process_communication/allowing_apps_and_websites_to_link_to_your_content/enabling_universal_links)


Huang, Z. (2020, 12 mei). A complete guide to mobile app deep linking | Adjust. Geraadpleegd op 31 mei 2020, van https://www.adjust.com/blog/dive-into-deeplinking/   
Patel, N. (2020, 23 januari). The Definitive Guide to Mobile Deep Linking. Geraadpleegd op 31 mei 2020, van https://neilpatel.com/blog/mobile-deep-linking/