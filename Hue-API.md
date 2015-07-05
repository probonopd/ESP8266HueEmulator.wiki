# Hue API

When developing the emulator, i found it useful to see actual requests and responses. For that I used `sudo java -jar HueEmulator-v0.4.jar` from http://steveyo.github.io/Hue-Emulator/. No information on this page is coming from actual Hue devices or proprietary sources, everything is derived by looking at the responses given by the Open Source `HueEmulator-v0.4.jar`.

## Step 1: Discover the bridge

To discover the bridge, clients can use the mechanisms described in this Wiki under "Discovery". The result of the discovery phase is that the client has the IP address of the bridge. (Interestingly enough, the client was not able to retrieve the IP from `HueEmulator-v0.4.jar` which might be a bug therein).

## Step 2: Authenticate

The client sends the following HTTP POST data to `/api`:
```
{  "username" : "e7x4kuCaC8h885jo",  "devicetype" : "clientname#devicename"}
```
with `clientname` = the name of the client app and `devicename` = the name of the device the client app is running on.

The bridge responds with

```
[  
   {  
      "error":{  
         "address":"",
         "description":"link button not pressed",
         "type":"101"
      }
   }
]
```
Note that there __are__ brackets around this response.

However, if the button on the bridge is pressed (or if the username has been whitelisted before), then the bridge responds with
```
[  
   {  
      "success":{  
         "username":"e7x4kuCaC8h885jo"
      }
   }
]
```

Note that there __are__ brackets around this response.

At this time the Bridge probably persists (saves) the username and the devicetype, and whitelists them. The purpose of this is so that only clients can interact with the bridge which have been authorized by pressing the button on the bridge.

## Step 3: Get information about the bridge

The bridge responds with:

```
{  
   "portalservices":false,
   "gateway":"192.168.2.1",
   "mac":"00:00:88:00:bb:ee",
   "swversion":"01005215",
   "linkbutton":false,
   "ipaddress":"192.168.0.13:80",
   "proxyport":0,
   "swupdate":{  
      "text":"",
      "notify":false,
      "updatestate":0,
      "url":""
   },
   "netmask":"255.255.255.0",
   "name":"Philips hue",
   "dhcp":true,
   "proxyaddress":"",
   "whitelist":{  
      "e7x4kuCaC8h885jo":{  
         "name":"clientname#devicename",
         "last use date":"2015-07-05T16:48:18",
         "create date":"2015-07-05T16:48:17"
      }
   },
   "UTC":"2012-10-29T12:05:00"
}
```

Note that there are __no__ brackets around this response.