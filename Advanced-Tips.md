## Action Overhead

The tutorial set up a trigger with an event, a condition, and an action. But actions aren't really necessary and just add unneeded overhead. Rather than registering to an event like so... 

```C#
bool myTriggerCondition()
{
    return thingBeingCheckedStatus == expectedStatus; 
}

void myTriggerAction()
{
    // Do whatever actions
}

void SetUpTrigger()
{
    trigger myTrigger = CreateTrigger();
    TriggerRegisterEvent(myTrigger, ...);
    TriggerAddCondition(myTrigger, Condition(myTriggerCondition));
    TriggerAddAction(myTrigger, myTriggerAction);
}
```

It's better practice to just call the action from your condition like the following...

```C#
bool myTriggerCondition()
{
    if(thingBeingCheckedStatus == expectedStatus)
    {
        myTriggerAction();
    }
    return true;
}

void myTriggerAction()
{
    // Do whatever actions
}

void SetUpTrigger()
{
    trigger myTrigger = CreateTrigger();
    TriggerRegisterEvent(myTrigger, ...);
    TriggerAddCondition(myTrigger, Condition(myTriggerCondition));
    // No need to add action, action function called from condition if condition met
}
```

## Avoid TriggerSleepAction 

You might have noticed the dynamic follow through time isn't as precise as you might have hoped. This is probably due to using TriggerSleepAction. TriggerSleepAction isn't accurate with respect to things like game lag or the game being paused. If your code relies on precise timing, you should use timers instead. 

You could add a helper like the following to do something after a delay with a timer.
```C#
public static void InvokeDelayed(this System.Action func, float delay)
{
    var timer = CreateTimer();
    TimerStart(timer, delay, false, () =>
    {
        DestroyTimer(timer);
        func();
    });
}
```

This helper could replace TriggerSleepAction usage like...

```C#
TriggerSleepAction(10.0f);
DisplayTextToPlayer(GetLocalPlayer(), 0, 0, "Delayed Message");
```

to instead be...

```C#
System.Action print = () =>
{
    DisplayTextToPlayer(GetLocalPlayer(), 0, 0, "Delayed Message");
};
InvokeDelayed(print, 10.0f);
```

And your timings will be more resilient to things like game lag. 
