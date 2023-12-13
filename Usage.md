## Setting up the Event System
Before creating the event system make sure your game has an "Init" scene. This is a scene where you can safely initialize systems that will exist throughout the runtime of the game. This can be your splash, disclaimer or a blank loading scene which will not be loaded ever again in your game. Once you have such a scene, make sure to add it to the build settings at index 0, which indicates that it will be the first scene to load.
Once this has been achieved, in your toolbar, you can navigate to Radioactive Goat > Event System > Create Event System. This will create the event system in your initializer scene. That's it, you're now ready to start using the event system.

## Creating events
Creating new events is simple. You just need to inherit from the `Event<T>` class. The generic class expects a derived class of IEventArgs interface. You can place your arguments inside of this class.
```cs
public class MyEventArgs : IEventArgs
{
    public float oldValue;
    public float newValue;
}

public class MyEvent : Event<MyEventArgs> 
{
    //You can leave this class empty. 
}
```
Note that you need not create a new argument class for every event you create, you can reuse your arguments, e.g., you can have a float argument class that can store old and new value and you can use that to track any event where a floating value is changed.

## Using the Event Debugger
The event debugger has 3 panels:
- **Events**: This panel shows the currently registered events in the system.
- **Subscribers**: When you select an event from the Events panel all the subscribers to that event will be shown in this list.
- **Invoke Stack**: This is a list of event invocations. Each invocation shows its timestamp and the event that was invoked. You can expand the foldout on each entry to view the arguments that were passed to the events. You can also change the size of the stack to control how many events are shown.
