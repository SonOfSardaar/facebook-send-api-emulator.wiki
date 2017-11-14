You can also update configuration of the emulator using rest API

update configuration
Any keys not set up in ENV will be save to json data file.

[PUT] http://localhost:3000/v2.6/configuration

`{`
    `"configuration":{`
`    	"webHookUrl": "http://localhost:9191/customer/converse/v1/channels/facebook/conversation",`
        `"pageScopeId": "5436671887007625",`
        `"appSecret": "ec593732a9ae9748451e9527c4d1a9e3",`
        `"pageAccessToken": "TTTTTTT"`
    `}`
`}`

Display active configuration
[GET] http://localhost:3000/v2.6/configuration
