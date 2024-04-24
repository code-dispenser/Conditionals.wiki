<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/Conditionals/main/Assets/icons-64.png" align="center" height="48px"> Section summary. 
</h3>

This section of the wiki goes into greater detail regarding the creation and registration of custom evaluators, local event handlers and dynamic event handlers.

### Custom condition evaluators
Condition evaluators evaluate the text or expression stored within the respective condition's ***ExpressionToEvaluate*** property. For conditions 
marked as lambda predicates, the evaluator can simply use the compiled Func&lt;TContext,bool&gt; predicate stored in the ***CompiledPredicate*** property.

If you require more control over a condition that uses a lambda predicate, or if you wish to use your own type of expressions and parsing 
mechanism, and/or require dependency injection within the evaluator, you can create your own evaluator and register it with your chosen IOC container and the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs).

#### Creating custom evaluators

To create a custom evaluator, you need to implement either the [ICustomEvaluator&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/IConditionEvaluator.cs) interface or the [CustomEvaluatorBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/ConditionEvaluatorBase%5BT%5D.cs) abstract 
class, which itself implements the aforementioned interface. Unless you wish to create your own token replacement mechanisms for failure 
messages, it is recommended to implement the [CustomEvaluatorBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/ConditionEvaluatorBase%5BT%5D.cs) class, which provides methods for dealing with replacing tokens 
within condition failure messages.

A failure message can have replacement tokens using the syntax ```@{PropertyName}``` which get replaced by the value of the the respective property. For example, if the failure message 
was: ```"@{Name}, you do not qualify"``` and the ***Name*** property value was ```"John"``` then after replacing the token, the failure message would read: ```"John, you do not qualify".```

The [CustomEvaluatorBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/ConditionEvaluatorBase%5BT%5D.cs) handles these replacements with the use of a compiled regex pattern stored in its ***MessageRegex*** protected static property.

When using your derived evaluator, the base class methods **BuildFailureMessage** and **GetPropertyValueAsString** allow you to pass in your own regex for custom token replacements 
and/or the text to be used if the property is not found or the property value is null (the default is "N/A"). If this is not enough, you can simply override the methods 
as they are marked as virtual.

Evaluators can be created as closed generic types by providing the type parameter to the base class or interface. This allows for the use of a specific data type 
within the evaluator. Alternatively, leaving the generic open provides the ability to deal with differing data types.

For example we could create a custom evaluator for the Customer type in order to have the type information available within the evaluator or we could leave it open:

```c#
public class MyCustomerEvaluator : ConditionEvaluatorBase<Customer>
{
    public override Task<EvaluationResult> Evaluate(Condition<Customer> condition, Customer data, CancellationToken cancellationToken, string tenantID = "All_Tenants") 
    { 
    }
}

// Or left open:

public class MyGenericEvaluator<TContext> : ConditionEvaluatorBase<TContext>
{
    public override Task<EvaluationResult> Evaluate(Condition<TContext> condition, TContext data, CancellationToken cancellationToken, string tenantID = "All_Tenants")
    {
    }
}
```


Open generics will be instantiated and closed with the respective condition's data type during the evaluator resolution process.

Your derived class is required to implement the **Evaluate** method which returns a ***Task&lt;[EvaluationResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs)&gt;***.

Finally, the Condition will need to be given the name of the evaluator, which, during the evaluation process, will be used to obtain an instance of the named evaluator 
from either the condition engine's cache or your IOC container if registered for dependency injection.

**Note:** To maintain consistency with the built-in evaluators, failure messages are set to **String.Empty** in successful evaluations. If an unhandled exception occurs 
within your evaluator, the respective condition will catch the exception and create a [ConditionResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionResult.cs) with its ***IsSuccess*** property set to false, adding the exception 
to its List&lt;Exception&gt; ***Exceptions*** property. The failure message will then be set with the condition's failure message without attempting any token 
replacements. It is advisable to handle errors in your custom evaluators and return an evaluation result with its properties set to the desired values. 
The [EvaluationResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) has an optional ***Exception*** property that can be used to pass the exception along with the result back to the respective condition, which
will add the exception to the ConditionResult ***Exceptions*** property without altering the ***IsSuccess*** property that was provided.

To see a working examples of both open and closed custom evaluators please see the demo project area [02 - Conditions/2c-Custom-Predicate-Conditions](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/02%20-%20Conditions/2c-Custom-Predicate-Conditions.cs) and [02 - Conditions/2d-Custom-Conditions](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/02%20-%20Conditions/2d-Custom-Conditions.cs).

#### Registering evaluators not requiring dependency injection

For evaluators not requiring dependency injection, you only need to register your evaluator with the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) using its **RegisterCustomEvaluator** method, 
which requires as arguments the name of the evaluator and its Type.

**Note:** It is important to remember to register the type correctly. For example, when registering the MyGenericEvaluator&lt;TContext&gt; evaluator from the 
previous section, the type argument, as it is an open generic, would be **typeof(MyGenericEvaluator&lt;&gt;)**. Registering the closed generic evaluator 
MyCustomerEvaluator would simply be **typeof(MyCustomerEvaluator)**

#### Registering evaluators requiring dependency injection

For evaluators requiring dependency injection, you need to ensure that you have set up the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) with the IOC container so it is initialized 
with the **Func&lt;Type, object&gt;** constructor argument. This callback is used to resolve the evaluator Type from the IOC container when needed. Next, 
you will need to register your evaluator with the IOC container. Finally, you instruct the condition engine to use the IOC-registered evaluator. To do 
this, you use the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) **RegisterCustomEvaluatorForDependencyInjection** method, which requires the name of the evaluator and its Type, open 
or closed generic as described in the previous section.

Please see the [Program.cs](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Program.cs) file in the demo project that shows setting up the condition engine for dependency injection using either Autofac or the Microsoft container from the Microsoft.Extensions.DependencyInjection package.

### Conditions for custom evaluators

To use custom evaluators, you need to use either the [CustomPredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs) or the [CustomCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/CustomConditions%5BT%5D.cs) classes, both of which allow you to assign the name of the evaluator that you would like to use to perform the evaluation.

#### [CustomPredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs)

This class uses and sets its type as using a lambda predicate expression. In addition to allowing you to assign the name of the evaluator to use, it also allows you to pass 
additional data to the evaluator via its ***AdditionalInfo*** property, which is a **Dictionary&lt;string, string&gt;**.

The code snippet below is taken from the demo project area [02 - Conditions/2c-Custom-Predicate-Conditions](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/02%20-%20Conditions/2c-Custom-Predicate-Conditions.cs) which uses an evaluator registered with the name **MyCustomPredicateEvaluator**:
```c#
Dictionary<string,string> additionalData = new() { ["KeyOne"] = "Value One", ["KeyTwo"] = "Value Two" };

/*
    * Conditions are evaluated using Evaluators, the built-in evaluators have the EvaluatorName property set automatically. For custom conditions you need
    * to assign an Evaluator. For Custom conditions you will be using your own evaluator by implementing either the ConditionEvaluatorBase<TContext> abstract class or the 
    * IConditionEvaluator<TContext> interface which the abstract class inherits. It is preferable to implement the abstract base class as it has a couple of useful methods for 
    * the failure method token replacements instead of you creating your own (which you are free to do).
*/
var conditions = new CustomPredicateCondition<Customer>("CustomPredicateCondition", c => c.CustomerName == "SomeName", "Expected the Customer name to be \"SomeName\" but the value was @{CustomerName}",
                                                                "MyCustomPredicateEvaluator", additionalData);

var rule = new Rule<None>("WithCustomPredicateCondition", None.Value,new ConditionSet<None>("SetOne", None.Value, conditions));
```

#### [CustomCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/CustomConditions%5BT%5D.cs)

This class sets its condition type to that of a custom expression, which accepts a string for its constructor argument **expressionToEvaluate**. Your custom 
evaluator will then need to interpret this value for its evaluation. The class also allows you to pass additional data to the evaluator via its ***AdditionalInfo*** 
property, which is a **Dictionary&lt;string, string&gt;**.

The code snippet below is taken from the demo project area [02 - Conditions/2d-Custom-Conditions](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/02%20-%20Conditions/2d-Custom-Conditions.cs) which uses an evaluator registered with the name **ProbeConditionEvaluator**:
```c#
/*
    * Custom conditions allow you to specify free text in the ExpressionToEvaluate property in a format that your custom evaluators understands.
    * You can use this and the Dictionary<string,string> AdditionalInfo property to pass instructions to your evaluator.
    * 
    * Please see the code in the ProbeConditionEvaluator.cs file 
*/
Dictionary<string, string> additionalInfo = new() { ["MeanValue"]="50", ["MinValue"]="20", ["MaxValue"]="80" };

var probeCondition  = new CustomCondition<Probe>("ProbeValueCondition", "CalibrationTest", "Probe outside of expected norm", nameof(ProbeConditionEvaluator), additionalInfo);
var probeRule       = new Rule<None>("ProbeRule", None.Value, new ConditionSet<None>("ProbeSet", None.Value, probeCondition));
```


### Events and associated event handlers
### Events

Both rules and conditions can have an associated event. An event for a [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) is created by implementing the [RuleEventBase&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/RuleEventBase%5BT%5D.cs) abstract class, an event for a condition 
(types derived from [Condition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/Condition%5BT%5D.cs)), is created by implementing the [ConditionEventBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/ConditionEventBase%5BT%5D.cs) abstract class. Both types of events can be handled by either local event handlers, 
dynamic event handlers, or both.

Dynamic event handlers are created and registered with an IOC container, which are then resolved each time the associated event is raised.

An example of creating an event for a rule and condition (using primary constructors), taken from the demo project are shown below:

```c#
/*
    * The associated rule in this instance does not need a return value so the type None is used for the type parameter.
*/
public class CheckTotalRuleEvent(string senderName, bool isSuccessEvent, None successValue, None failureValue, string tenantID, List<Exception> executionExceptions) 
    : RuleEventBase<None>(senderName, isSuccessEvent, successValue, failureValue, tenantID, executionExceptions)
{
}

// And for a condtion event

/*
    * The associated condition is using the Order type for its context so that is used as the type parameter.
*/
public class CheckTotalConditionEvent(string senderName, bool isSuccessEvent, string jsonContextData, string tenantID, List<Exception> conditionExceptions, Exception? conversionException = null)
    : ConditionEventBase<Order>(senderName, isSuccessEvent, jsonContextData, tenantID, conditionExceptions, conversionException)
{ 
}

```

**Note:** Other than creating the type, no further implementation is necessary. The rules and conditions just need to know the type so they can be created 
dynamically with the appropriate values at runtime.

To associate the event with the rule or condition, you set the respective ***EventDetails*** property with an instance of the **EventDetails** class. To create an instance 
of this class, you simply call the **EventDetails.Create&lt;TEvent&gt;** factory method, where the type parameter TEvent is the event type. Optionally, you can provide
the enumerated [EventWhenType](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Seeds/Enums.cs) value; the default value of **OnSuccessOrFailure** is used if not specified.

```c#
var eventCondition  = new PredicateCondition<Order>("CheckTotalCondition", o => o.OrderTotal >= 5000, "No checks required for totals under 5000", EventDetails.Create<CheckTotalConditionEvent>());

var eventRule       = new Rule<None>("EventRule", None.Value, new ConditionSet<None>("EventConditionSet", None.Value, eventCondition), EventDetails.Create<CheckTotalRuleEvent>(EventWhenType.OnFailure));
```

#### Creating and registering local event handlers to receive events

Local event handlers, such as those in forms and view-models, need to create a method that satisfies the named delegate **HandleEvent&lt;TEvent&gt;** (shown below), 
where TEvent is the type of the event to be handled.

```c#
public delegate Task HandleEvent<TEvent>(TEvent theEvent, CancellationToken cancellationToken) where TEvent : IEvent;
```
Using the example event classes shown earlier the respective handlers would be similar to:

```c#

public static async Task CheckTotalRuleEventHandler(CheckTotalRuleEvent theEvent, CancellationToken cancellationToken)
{
}

public async Task CheckTotalConditionEventHandler(CheckTotalConditionEvent theEvent, CancellationToken cancellationToken)
{
}

```

Once the local event handlers have been created, you then need to inform the condition engine that you wish to subscribe to the event, specifying 
the event handler that will be used to handle the event. To do so, you call the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) **SubscribeToEvent&lt;TEvent&gt;** method, which accepts a 
method that implements the named delegate **HandleEvent&lt;TEvent&gt;** (shown earlier), where TEvent is the type of event. This method returns an instance of the [EventSubscription](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventSubscription.cs) class. 
Its purpose is to facilitate unsubscribing from the event. It achieves this via its **Dispose** method, which you can call at any time and/or just call 
in your form or view-models dispose method as part of any clean-up routines. The subscription process uses **WeakReference** instances, checking its ***Target*** 
property prior to calling the handler. If null, the event subscription is removed.

```c#
var ruleEventSubscription      = _conditionEngine.SubscribeToEvent<CheckTotalRuleEvent>(CheckTotalRuleEventHandler);
var conditionEventSubscription = _conditionEngine.SubscribeToEvent<CheckTotalConditionEvent>(CheckTotalConditionEventHandler);
```

#### Creating and registering dynamic event handlers to receive events

In order to use dynamic events, you need to create a class that implements the [IEventHandler&lt;TEvent&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/IEventHandler.cs) interface, where TEvent is the type of event to be handled. Once created, this class then needs to be registered with your IOC container.

The code below is taken from the demo project:
```c#
public class CheckRuleEventDynamicHandler : IEventHandler<CheckTotalRuleEvent>
{
    /*
        * Your class just needs to implement the interface IEventHandler<TEvent> closing the generic with the type of event you wish to handle.
        * The class then needs registering with your DI container, please see the program file di container setup(s).
    */
    public async Task Handle(CheckTotalRuleEvent theEvent, CancellationToken cancellationToken = default)
    {
        /*
            * The rule events do not contain the condition data as they could contain many conditions.
            * These events mainly inform you about the success or failure of a rule. If there were any exceptions during the
            * the processing the of the rule they will be contained in the List<Exception> ExecutionExceptions property
        */ 
        
        await Console.Out.WriteLineAsync($"Received the event from {theEvent.SenderName} in the dynamic handler, the rule evaluated to: {theEvent.IsSuccessEvent}.");
        await Console.Out.WriteLineAsync("");
    }
}

public class CheckTotalConditionEventDynamicHandler : IEventHandler<CheckTotalConditionEvent>
{
    /*
        * Your class just needs to implement the interface IEventHandler<TEvent> closing the generic with the type of event you wish to handle.
        * The class then needs registering with your DI container, please see the program file di container setup(s).
    */
    public async Task Handle(CheckTotalConditionEvent theEvent, CancellationToken cancellationToken = default)
    {

        await Console.Out.WriteLineAsync($"Received the event from {theEvent.SenderName} in the dynamic handler, the condition evaluated to: {theEvent.IsSuccessEvent}.");
        await Console.Out.WriteLineAsync($"Serializing the order data resulted in: {(theEvent.ConversionException is null ? "no conversion error" : theEvent.ConversionException.Message)}");
        /*
            * The ConversionException gets set if there is an error trying to serialize the data using the default Json ... 
            * It also gets set if there is an error trying to deserialize the json string back to the type of data serialized.
            * The Order is a record type so just using its ToString to have it all printed using the WriteLineAsync method.
        */
        string deserializedData = theEvent.TryGetData(out Order? order) ? order!.ToString() : theEvent.ConversionException!.Message;

        await Console.Out.WriteLineAsync(deserializedData);
        await Console.Out.WriteLineAsync("");
    }
}

/*
    * Microsoft container registration in the program.cs file
    * .AddTransient<IEventHandler<CheckTotalConditionEvent>, CheckTotalConditionEventDynamicHandler>()
    * .AddTransient<IEventHandler<CheckTotalRuleEvent>, CheckRuleEventDynamicHandler>()
    *
    * Or Autofac registration
    *
    * .RegisterType<CheckTotalConditionEventDynamicHandler>().As<IEventHandler<CheckTotalConditionEvent>>().InstancePerDependency();
    * .RegisterType<CheckRuleEventDynamicHandler>().As<IEventHandler<CheckTotalRuleEvent>>().InstancePerDependency();
*/

```


**Note:** You do not need to register the event handler with the condition engine, but the condition engine does need linking to your IOC container, as discussed earlier, via its Func<Type, object> constructor argument.