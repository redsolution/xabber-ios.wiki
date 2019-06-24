Welcome to the xabber-ios wiki! Here are some notes regarding current testing stage.

## Preface

1. Xabber for iOS is a very incomplete product at the moment. It does not have proper support for such XMPP features as authorization requests. We DO support sending media and VoIP calls, but e2ee is currently not supported. The goal of this stage is to establish a reliable connection between client and server. 

2. Xabber does support Message Archive (XEP-313), Message Carbons (XEP-0280), Push notifications (XEP-0357). We aim to achieve full sync between more mature clients such as [Xabber for Web](https://github.com/redsolution/xabber-web) or [Xabber for Android](https://github.com/redsolution/xabber-android), that make emphasis on recent user conversations. Ideally working iOS client should have exactly same conversation list as other clients, and should act in sync with them, as much as it is possible with push notifications.

3. Xabber for iOS uses [Background Update](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/CreatingtheNotificationPayload.html) Notifications, that have an advantage over **alert** type notifications is that they do not deliver any readable content over Apple's services. The downside is that they are less reliable. Currently used notifications can also be turned off if a user swipes the app. This can be remedied only by using a more reliable VoIP background notifications, which we plan to do, eventually.

## Joining Beta Testers

</preview>

We're using a TestFlight service by Apple for beta testing. To join beta testing, please follow this [link](https://testflight.apple.com/join/s5uARgJ6). 

## Known issues

1. Background work can be disabled by swiping it away from recent apps
2. No support for auth requests and messages from outside of roster. Messages from such contacts will be displayed as unread and can't be read until contact is added to the roster
3. Sometimes displays an incomplete chat history. Having received first and last of a stream of notifications, it might lose middle section in some cases. We're working on it

For any other encountered issues, please use [this](../issues) issue tracker. It would be best if you provide a detailed instruction how to reproduce encountered issues. Videos of weird behaviour are cool, too. 