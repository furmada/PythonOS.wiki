### NotificationQueue class

The `NotificationQueue` class manages the notifications visible to the user. It is automatically initialized and accessible via the `state`.

`NotificationQueue ()`

Accessible via `state.getNotificationQueue()`.

Object Variables

* `list notifications` The list of `Notification` objects in the queue.
* `bool new` Whether a new (unread) notification is present.

Methods

* `sweep ()` Remove all inactive notifications from the queue.
* `push ( Notification notification )` Inserts the notification at the top of the queue.
* `clear ()` Clears the queue.