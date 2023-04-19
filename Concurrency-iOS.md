Welcome to the iOS-Notes wiki!

* Executing Multiple things at the same time
* Execute tasks on multiple threads or Use background thread for networking and main thread for UI

DispathQueue: Global is concurrent

Priority settings:
User Interactive : animation, updating UI
User Initiated: QOs prevent the user from actively using the app
Default: app decides 
Utility
Background: cleanup , do in background
Unspecified

# Serial Queue

let queue = DispatchQueue(label:"SerialQueue")
queue.async{
//this task is executed first
}
queue.async{
//this task is executed second
}

# Concurrent Queue
let queue = DispatchQueue(label:"ConcurrentQueue", attributes:.concurrent)
queue.async{
}
queue.async{
}
//Tasks will start in order they are added but can finish in any order

# Background Queue

DispatchQueue.global().async{
//download image
> DispatchQueue.main.async{

> //refresh UI
> }
***

}