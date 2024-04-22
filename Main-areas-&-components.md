<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/Conditionals/main/Assets/icons-64.png" align="center" height="48px"> Section summary. 
</h3>

This section of the wiki explains the various components that constitute the overall Conditionals library package and also elucidates parts of the source 
code structure to facilitate cross-referencing in case of any ambiguity.

The source code is organised into logical groupings of functionality. You can find these groupings in the 'Areas' folder within the source code.
This section will correspond with those areas, providing a comprehensive understanding of the library's architecture and organisation

### Engine
#### [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs)

The condition engine serves as a facade into the system for storing and retrieving rules and condition evaluators, communicating with any associated IOC container, and managing the eventing mechanism. 
It also allows the ingestion of JSON formatted rules via the [JsonRuleConverter](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/FormatConverters/JsonRuleConverter.cs).

The condition engine's constructor accepts a callback function to interact with an IOC container. This is particularly useful for applications 
requiring dynamic event handling and/or custom evaluators requiring dependency injection.

### Caching
#### [InternalCache](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Caching/InternalCache.cs)

This class is responsible for caching instances of rules, built-in condition evaluators, and custom condition evaluators. It also caches details of condition 
evaluators registered with an IOC container. Interaction with this cache occurs through public methods on the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs).

#### [CacheKey](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs)

This is a simple record type that utilises the combination of its properties (strings) ***ItemName***, ***TenantID***, and ***CultureID*** to form a key 
for the cached item. The ***TenantID*** and ***CultureID*** default to **'All_Tenants'** and ***'en-GB'*** respectively.

The ***TenantID*** property is intended for multi-tenant scenarios, where you may want to store specific rules for specific tenants. ***CultureID*** is used 
for specifying the language of failure messages within conditions, allowing you to use a specific language different from the default.

The combinations of ***ItemName***, ***TenantID***, and ***CultureID*** property values should enable you to create and store rules specific to your needs.

#### [CacheItem](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs)
This is a simple wrapper that currently has one property, ***Value***, the object to hold in cache.

**Note:** The cache key and cache item classes listed below are located in the Models folder, with other non-behavioural POCO classes.

### Events
#### [EventAggregator](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventAggregator.cs)

Events can be associated with a rule or individual conditions, which are then handled by local event  handlers, such as in forms or view-models, or by 
instances of dedicated event handling classes registered with an IOC container and created on demand.

This internal class is responsible for assigning and managing [EventSubscription](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventSubscription.cs) instances, requesting dynamic event handlers
from any registered with an IOC container, and for publishing rule and condition events. Interaction with the [EventAggregator](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventAggregator.cs) 
occurs via public methods on the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs).

#### [EventDetails](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventDetails.cs)

This class holds the **Type** of event that should be raised/published and an enumerated value indicating when the event should be published. All events 
are raised asynchronously in a fire-and-forget manner. Therefore, any unhandled exceptions in the event handlers are simply swallowed.

#### [EventSubscription](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventSubscription.cs)

This class is returned when you subscribe to an event. Its only responsibility is to enable unsubscribing from the event by calling its **Dispose** 
method or automatically if it goes out of scope. When subscribing to an event, you assign a handler to be used, and this is stored as a **WeakReference** 
within the [EventAggregator](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventAggregator.cs) and managed accordingly.

#### [RuleEventBase&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/RuleEventBase%5BT%5D.cs)

This is the base class that should be implemented when creating specific rule events. The type parameter **T** represents the type of value that is returned by 
the [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs). The derived classes act as a type that the system can dynamically create when needed.

#### [ConditionEventBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/ConditionEventBase%5BT%5D.cs)

This is the base class that should be implemented when creating specific Condition events. The type parameter **TContext** represents the type of data 
context used by the [Condition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/Condition%5BT%5D.cs) and associated condition evaluator. The derived classes act as a type that the system can dynamically create when needed.

#### [IEventHandler&lt;TEvent&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/IEventHandler.cs)

Both local and dynamic event handlers should implement the [IEventHandler&lt;TEvent&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/IEventHandler.cs) interface, where the type parameter TEvent is a type derived 
from [RuleEventBase&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/RuleEventBase%5BT%5D.cs) or [ConditionEventBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/ConditionEventBase%5BT%5D.cs).

### Rules

#### [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs)

The Rule class is responsible for holding one or more [ConditionSet&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ConditionSet%5BT%5D.cs) instances, with each condition set holding a condition tree in its ***BooleanConditions*** property. The type parameter **T** represents the type of value that is returned by the [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) from the rule's ***Evaluate*** method. Additionally, the rule can be output to a JSON formatted string using its **ToJsonString** method.

When the rule's ***Evaluate*** method is called, either from the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) or directly, the rule then delegates this call to each [ConditionSet&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ConditionSet%5BT%5D.cs). Each condition set, in turn, triggers the evaluation of the condition tree. The ***Evaluate*** method of each condition is called depending on the short-circuiting logic used.

The [ConditionSet&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ConditionSet%5BT%5D.cs) instances with in the rule are evaluated using the short-circuiting OrElse (||) logical operator. Therefore, if the first set succeeds, no further evaluations are needed.

A rule can have associated [EventDetails](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventDetails.cs), and the event, whether for **OnSuccess**, **OnFailure**, or **OnSuccessOrFailure**, is raised once the [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) is known but prior to the [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) being returned. Events are published/raised using an asynchronous fire-and-forget strategy, with any exceptions in the event handlers not propagating back to the caller.

Note: Unlike the **WaitForAll** strategy used in the [Devs' Rule](https://github.com/code-dispenser/DevsRule) library, the rule result will most likely return before the event handler code is executed.

#### [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs)

A rule result is returned from the [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) ***Evaluate*** method. The type parameter **T** represents the type of success or failure value returned from the rule 
result.

The [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) contains a ***SetResultChain*** property, which holds the last [ConditionSetResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionSetResult.cs) of the last condition set evaluation. This condition
set result, in turn, contains a result chain of conditions and prior condition set results, providing access to all aspects of the evaluation. Furthermore, the rule result contains aggregated lists of 
failed messages from failed condition evaluations, an aggregated list of any exceptions that may have occurred during the evaluation process, and aggregated timing information regarding how long various 
processing stages took to complete.

**Note:** The rule result class is located in the Models folder, with other non-behavioural POCO classes.


### Conditions

Conditions are fundamental to the system and serve as the smallest units combined to form a boolean expression tree within their parent condition set.

#### [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs)

The abstract base class is implemented by the derived condition classes and serves to facilitate the construction of a boolean condition tree. Each 
operand within the tree represents a condition that returns a boolean value. The logical operators [AndAlsoConditions](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanClasses.cs) and [OrElseConditions](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanClasses.cs), implemented as subclasses of the [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs) class, are used to combine these conditions.

#### [AndAlsoConditions](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanClasses.cs)

Represents the logical short-circuiting AndAlso (&&) operator. The class holds a left and right operand, each derived from the [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs) abstract class.

#### [OrElseConditions](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanClasses.cs)

Represents the logical short-circuiting OrElse (||) operator. The class holds a left and right operand, each derived from the [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs) abstract class.

#### [Condition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/Condition%5BT%5D.cs)

The condition class holds all the information required for an evaluation, excluding the instance data. The type parameter **TContext** represents the type 
of data used by the condition and its associated condition evaluator. You cannot create an instance of this class directly; instead, you use its 
derived classes [PredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs), [CustomPredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs), [RegexCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/RegexCondition%5BT%5D.cs), and [CustomCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/CustomConditions%5BT%5D.cs). These classes serve as groupings of constructor overloads that would otherwise 
need to be placed within the Condition class.

The condition class implements both the [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs) abstract class and the [ICondition](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ICondition.cs) interface, distinguishing it from other classes that implement BooleanConditionBase.

#### [PredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs)

Used to create a condition that will have a compiled lambda predicate.

#### [CustomPredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs)

Used to create a condition that will have a compiled lambda predicate but with additional data and a named custom evaluator.

#### [RegexCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/RegexCondition%5BT%5D.cs)

Used to create a condition that will have a property path and associated regular expression information instead of a compiled predicate.

#### [CustomCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/CustomConditions%5BT%5D.cs)

Used to create condition that can that has a custom string expression, associated information and a named custom evaluator.

#### [ConditionResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionResult.cs)

An instance of this class is returned from the [Condition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/Condition%5BT%5D.cs) **Evaluate** method and contains all information pertaining to the evaluation: failure messages, 
exceptions, timing information, and the data used for the evaluation. The [ConditionResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionResult.cs) has a ***ResultChain*** property which holds the prior 
[ConditionResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionResult.cs), forming a chain containing the full evaluation history for the condition tree.

**Note:** The condition result class is located in the Models folder, with other non-behavioural POCO classes.

#### [ConditionSet&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ConditionSet%5BT%5D.cs)

This class holds the ***SetValue***, which is used as the value of the [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) ***SetValue*** property if the condition set evaluates to true (success value). 
The Rule class holds the failure value. Its ***BooleanConditions*** property, of type [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs), holds the condition tree to be evaluated.

### Evaluators

Condition evaluators are used to assess and evaluate the instructions stored within each condition's ***ExpressionToEvaluate*** property, utilising the input data provided for the evaluation. For each condition, an evaluator will be retrieved from the cache. If the evaluator is not found in the cache, it will be created and subsequently added to the cache. An open generic evaluator will be
closed with the conditions required data type (**TContext**).

Custom evaluators can be created as open or closed generic types and registered accordingly with the engine. These evaluators 
can be implementations of either the [ConditionEvaluatorBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/ConditionEvaluatorBase%5BT%5D.cs) abstract class or the [IConditionEvaluator&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/IConditionEvaluator.cs) interface, which the 
aforementioned abstract class inherits. The base class is generally more useful as it provides helper methods for replacing 
any tokens within the condition's failure messages.

Evaluators requiring dependency injection can be registered with an IOC container. However, these still need to be registered with the condition engine 
so that it can request the evaluator from the IOC container when needed. It's important to note that the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) is not an IOC container itself 
and therefore cannot create evaluators requiring constructor-injected properties.

#### [IConditionEvaluator&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/IConditionEvaluator.cs)

Contains the single method **Evaluate** that all evaluators must implement. The type parameter **TContext** is the data type used by both the condition
and its associated evaluator.

#### [CustomEvaluatorBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/ConditionEvaluatorBase%5BT%5D.cs)

Inherits the [IConditionEvaluator&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/IConditionEvaluator.cs) interface and adds concrete methods used to facilitate in the creation of failure messages by replacing any property tokens with property values.

#### [PredicateConditionEvaluator&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/PredicateConditionEvaluator%5BT%7D.cs)

This class is an implementation of the [ConditionEventBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/ConditionEventBase%5BT%5D.cs) abstract class. Its purpose is simply to provide data to a compiled predicate 
within the condition and to return an [EvaluationResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) indicating success or failure.

#### [RegexConditionEvaluator&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/RegexConditionEvaluator%5BT%5D.cs)

This class is an implementation of the [ConditionEvaluatorBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Evaluators/ConditionEvaluatorBase%5BT%5D.cs) abstract class. The condition to be evaluated will contain the property path, a regex 
pattern, and any .NET **RegexOptions** that the evaluator can use. The evaluator retrieves the data for the property specified in the condition and 
then uses the .NET **Regex.IsMatch** method to evaluate the data. It returns an EvaluationResult indicating success or failure.


#### [EvaluationResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs)

The result returned to the condition by all evaluators. It contains three properties: ***IsSuccess***, a boolean indicating whether the evaluation was successful 
or not; a ***FailureMessage*** property containing the failure message if the evaluation failed; and an optional ***Exception*** property to store any 
exception that may have occurred during the evaluation. By default, the failure message is taken from the condition being evaluated, with any property 
tokens being replaced with property values. If the evaluation is successful, the convention is to set the ***FailureMessage*** property to an empty string.

**Note:** The evaluation result class is located in the Models folder, with other non-behavioural POCO classes.


### Common

The Common folder contains subfolders containing classes common to the main areas described above. Two notable classes within the subfolder **FormatConverters** play important roles.

#### [JsonRuleConverter](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/FormatConverters/JsonRuleConverter.cs)

This class is responsible for converting JSON formatted strings into instances of rules, which consist of condition sets and conditions within the 
boolean expression tree. During this process, it compiles any lambda predicate expressions contained in custom predicate and predicate conditions. Access to 
the converter is via the [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) **IngestJsonRule&lt;T&gt;** and **RuleFromJson&lt;T&gt;** methods, the former after conversion calls the **AddOrUpdateRule&lt;T&gt;** method to add or update the instance of the [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) in cache, the latter does not.

#### [ConditionPrecedencePrinter](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/FormatConverters/ConditionPrecedencePrinter.cs)

This built-in condition precedence printer is an implementation of the [IConditionPrecedencePrinter](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Seeds/IConditionPrecedencePrinter.cs) interface, but you are free to create your own if necessary. 

The interface defines a single method, **PrintPrecedenceOrder**, which accepts a [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs) and returns a string. The purpose of a derived 
class is to recursively traverse the conditions within the boolean expression tree and build a string containing either the names of the conditions or 
their ***ExpressionToEvaluate*** property value, along with the operators separating these condition operands. This makes it much easier to understand the 
evaluation order and short-circuiting of conditions within the condition set.

The ***Evaluate*** methods of the condition engine, rule and condition set, accept an [IConditionPrecedencePrinter](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Seeds/IConditionPrecedencePrinter.cs) instance. Once at the level of the condition set, prior to the evaluation of the condition tree, a string representing the order of precedence 
is built and then assigned to the [ConditionSetResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionSetResult.cs) ***EvaluationPrecedence*** property. 

An example should makes this clearer:

```c#
var exampleTwo = new PredicateCondition<Customer>("ConditionOne", c => c.CustomerID == 101, "Failed customer number condition")
                    .AndAlso(new PredicateCondition<CustomerAccount>("ConditionTwo", a => a.AccountNo > 5555, "Failed account number conditions") //< < < We did the Or on the second condition
                    .OrElse(new PredicateCondition<Address>("ConditionThree", a => a.Country == "United Kingdom", "Failed the country condition")));
```

The above taken from the demo project if used as input to the **PrintPrecedenceOrder** method would output:
 
**(ConditionOne AndAlso (ConditionTwo OrElse ConditionThree))**
