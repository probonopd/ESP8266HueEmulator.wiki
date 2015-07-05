# API

When developing the emulator, i found it useful to see actual requests and responses. For that I used `sudo java -jar HueEmulator-v0.4.jar`. No information on this page is coming from actual Hue devices or proprietary sources, everything is derived by looking at the responses given by the Open Source `HueEmulator-v0.4.jar`.

## Step 1: Discover the bridge

To discover the bridge, clients can use the mechanisms described in this Wiki under "Discovery". The result of the discovery phase is that the client has the IP address of the bridge. (Interestingly enough, the client was not able to retrieve the IP from `HueEmulator-v0.4.jar` which might be a bug therein).

## Step 2: Authenticate

The client sends
```
{  "username" : "e7x4kuCaC8h885jo",  "devicetype" : "clientname#devicename"}
```
with `clientname` = the name of the client app and `devicename` = the name of the device the client app is running on.

The bridge responds with

```
[{"error":{"address":"","description":"link button not pressed","type":"101"}}]
```
However, if the button on the bridge is pressed, then the bridge responds with
```
[{"success":{"username":"e7x4kuCaC8h885jo"}}]
```
At this time the Bridge probably persists (saves) the username and the devicetype, and whitelists them. The purpose of this is so that only clients can interact with the bridge which have been authorized by pressing the button on the bridge.

