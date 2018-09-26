Lets say you have a facebook page / bot which is run by your web hook and you need want to test it without deploying it to cloud or without setting up **ngok**, then you can use this emulator to help you with that.

All you need is following information in hand and NodeJs installed on your system.

* _**SendApi.WebHookUrl**_  : Url to your web hook endpoint
* _**SendApi.PageScopeId**_ : Page Scope Id of your facebook page/app
* _**SendApi.AppSecret**_   : App secret of your facebook page/app 
* **_SendApi.Port_**        : Port on which this Send API emulator will start (default 3000)

Once you have all these items, 

**EITHER:** add these to your system variables with same names as above.

**OR:** run it with parameters as follows

npm start  --pageAccessToken=NA --port=3000 --pageScopeId=NA --webHookUrl=<url_to_your_webhook> --appSecret=<your_secret>

In command prompt navigate to your folder where you have cloned this repository and run the following commands

>`>npm install webpack -g`    [install webpack CLI if you don't have it already]

>`>npm install`    [this should install all the packages required to compile and run]

>`>npm run build`    [this is to build the html ui of the emulator]

>`>npm start`  [this will start your send api emulator]

Now you can browse your emulated messenger on http://localhost:3000 and the emulated Send API end point is listening on http://localhost:3000/v2.11

By default the emulated API sends callback data to an in-built demo webhook so that we can see it in action.

You should now be able see it working by sending "Hi" in the messenger window. Then try sending "Infinity Stones" to see more action.

Last thing you need to do is tell your application (the one you are working on) to point to http://localhost:3000/v2.11 instead of https://graph.facebook.com/v2.11