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
    TriggerRegister*Event(myTrigger, ...);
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
    TriggerRegister*Event(myTrigger, ...);
    TriggerAddCondition(myTrigger, Condition(myTriggerCondition));
    // No need to add action, action function called from condition if condition met
}
```
