Lets say you have a facebook page / bot which is run by your web hook

you need following information in hand before you can use this emulator

* SendApi.WebHookUrl  : Url to your web hook endpoint
* SendApi.PageScopeId : Page Scope Id of your facebook page/app
* SendApi.AppSecret   : App secret of your facebook page/app 
* SendApi.Port        : Port on which this Send API emulator will start (default 3000)

Once you have all these items, add these to your system variables with same names as above.

in command prompt navigate to your folder where you have cloned this repo, run the following commands
>`>npm install webpack -g`    [install webpack CLI]

>`>npm install`    [this should install all the packages required to compile and run]

>`>webpack`    [this is to build the html ui of the emulator]

>`>npm start`  [this will start your send api emulator]

now you can browse your emulated messenger on http://localhost:3000

and you your api (SendAPI / Messenger Platform) will be listening on http://localhost:3000/v2.6