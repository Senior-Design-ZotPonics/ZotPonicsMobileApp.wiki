## App File Hierarchy
![](https://github.com/Senior-Design-ZotPonics/Documentation/blob/master/App%20Hierarchy.png)

## API interaction
All API interactions are handled by the [services.dart](https://github.com/Senior-Design-ZotPonics/ZotPonicsMobileApp/lib/services.dart) file. More details can be found in the code's comments.

Make sure that any changes you make in the API code are reflected in the app code.

## Flutter Local Notifications
Making bi-weekly notifications has been quite tough. 

I have used the popular [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications) plugin. 
However, one big issue is that the plugin does not allow for bi-weekly notifications, only weekly. I have scoured all of Google trying to find a solution for this problem, but I have not found it.

From what I can assume, this problem is a result of the dev trying to create a plugin that works with both Android and iOS. On Android, it is possible to make a plugin that waits two weeks between notifications, but as far as I know, iOS does not allow this functionality.

So what I have done in the meantime is clone the entire plugin into our project, in the **flutter_local_notifications-1.4.2-modified/** and **flutter_local_notifications_platform_interface-1.0.1-modified/** folders. 

Then I modified the following files to allow for bi-weekly notifications:
- flutter_local_notifications_platform_interface-1.0.1-modified/lib/src/types.dart
- flutter_local_notifications-1.4.2-modified\android\src\main\java\com\dexterous\flutterlocalnotifications\FlutterLocalNotificationsPlugin.java
- flutter_local_notifications-1.4.2-modified\android\src\main\java\com\dexterous\flutterlocalnotifications\RepeatInterval.java
- flutter_local_notifications-1.4.2-modified/lib/src/flutter_local_notifications_plugin.dart
- flutter_local_notifications-1.4.2-modified/lib/src/platform_flutter_local_notifications.dart

I also modified this iOS file, but I don't know if it works:
- flutter_local_notifications-1.4.2-modified/ios/Classes/FlutterLocalNotificationsPlugin.m

Currently this modification works on my Android phone. I have not tried the app on iPhone yet. One of the major challenges would be getting this app to work on iPhones. You would probably need to find a workaround somehow.

Also, if you update the FlutterLocalNotifications plugin, make sure to update the pubspec.yaml file as well.