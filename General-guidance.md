<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/Conditionals/main/Assets/icons-64.png" align="center" height="48px"> Section summary.
</h3>

This section offers additional guidance on topics such as exceptions, how they are handled, and their potential impact on the processing of a rule.
It covers the limitation of using enums in lambda predicates, builders and the static methods on the [EventDetails](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventDetails.cs) and [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) classes as well as covering,
usage in multi-tenant scenarios, replacement of failure message values, and handling messages in different languages.
It also briefly discusses the usage of the extension methods on the RuleResult class [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) that enable chaining of rule evaluations 
and performing interim actions (Action&lt;RuleResult&lt;T&gt;&gt;) during the chaining process. 

### Exceptions

During the creation and/or ingestion of rules, the condition engine may throw exceptions when necessary to prevent or at least reduce the number 
of potentially erroneous rules being cached and used. Once a rule has been added to the condition engine's internal cache, exceptions that may 
occur during the evaluation of a rule may not be thrown directly to the caller. Instead, they may be added to the instances of the [EvaluationResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs), 
[ConditionResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionResult.cs), and [ConditionSetResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionSetResult.cs) classes, and then exposed via the [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) class's ***Exceptions*** property.

A rule ([Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs)) consists of one or more condition sets ([ConditionSet&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ConditionSet%5BT%5D.cs)), with each set having a ***BooleanConditions*** property of type [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs) that contains one 
or more conditions that are also of type BooleanConditionBase. These conditions held within the ***BooleanConditions*** property form a boolean expression 
tree of any depth using the short-circuiting AndAlso and OrElse logical operators. Condition sets on the other hand only use a short-circuiting OrElse logic 
between each condition set i.e. if the first condition set succeeds then the processing stops.

The above is necessary to understanding what happens if unhandled exceptions are encountered during condition evaluations.
The pseudo code path taken for a full evaluation starting from a rule is shown below; I say full evaluation path due to rules, condition sets and conditions 
each having an evaluate method that can be called directly, if necessary.
 
```
var result = await ConditionEngine.Evaluate -> (get)Rule.Evaluate -> (foreach)ConditionSet.Evaluate -> (recurse)BooleanConditionTree.Evaluate
```

The lowest evaluation level occurs during the evaluation of a condition within the boolean expression tree by a condition evaluator. This evaluation returns 
an [EvaluationResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) to the condition. Depending 
on the short-circuiting operator and the evaluation result, the condition evaluations will either stop and return a [ConditionResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionResult.cs) or proceed to evaluate the 
next condition. When encountering an error, the built-in evaluators set the ***Exception*** property of the evaluation result with the occurred exception and mark the 
result as failed by setting the ***IsSuccess*** property to false.

As you can use your own custom evaluators, it is possible that an evaluation result is marked as successful even if an error 
occurred, with the ***Exception*** property being set to the encountered exception.

The key takeaway is that the processing of the rule continues as normal. It is the ***IsSuccess*** property that is used to determine success. Any exceptions that may 
have occurred are added to the condition result's ***Exceptions*** collection, which are then aggregated in the condition set result's ***Exceptions*** 
collection, and finally added to the rule result's ***Exceptions*** collection.

Now that we understand what happens from the evaluation of a condition to receiving the final rule result, let's look at the other direction in which arguments 
are supplied to the **Evaluate** methods.

For a rule evaluation to occur, we need at least one condition set with its ***BooleanConditions*** property set, along with data for the evaluation, and 
the condition evaluator resolver, a delegate that returns a condition evaluator for each evaluation of a condition.

**Note:** Your cannot create a rule without a condition set, or a condition set without its ***BooleanConditions*** property being set.

If the rule **Evaluate** method receives a null argument for either the [ConditionEvaluatorResolver](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Seeds/Delegates.cs) or the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) argument, the respective 
exception is thrown without a rule result instance being created and returned.

The condition set **Evaluate** method performs the same check as you could be performing the evaluation at this point. From the perspective of starting 
at the rule obviously if the rule evaluate method has thrown an exception you will not get to the condition sets evaluate method.

If the rule has an event associated with it, then it is possible that an exception could occur while trying to dynamically create and raise the event. In 
this instance, given that events occur after the rule result is known, no exception is raised to the caller. Instead, a [RaiseEventException](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Exceptions/CustomExceptions.cs) is added to the 
rule result ***Exceptions*** collection.

The condition set's **Evaluate** method calls the **Evaluate** method on the ***BooleanConditions***, which will trigger the **Evaluate** method 
on the appropriate [Condition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/Condition%5BT%5D.cs) instance.

The condition's **Evaluate** method performs the same check as of both the rule and condition set as you could be performing the evaluation at this point.
From the perspective of starting at the rule or condition set, obviously if the rule or condition sets evaluate method has thrown an exception you will not 
get to the condition's evaluation method.

The condition **Evaluate** method checks whether the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) instance contains the data required by the condition and its associated condition evaluator. 
If the data is missing, a [MissingConditionDataException](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Exceptions/CustomExceptions.cs) is added to a failed condition result, and the processing continues depending on the short-circuiting 
operator type. 

Each condition will call the [ConditionEvaluatorResolver](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Seeds/Delegates.cs) with the name and context type to retrieve the correct evaluator. If an error occurs, a failed condition 
result will be returned with a [MissingEvaluatorResolverException](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Exceptions/CustomExceptions.cs) added to the ***Exceptions*** collection, and processing will continue.

Each condition, like rules, can have an event associated with it. If an exception occurs while trying to create and raise the event, a [RaiseEventException](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Exceptions/CustomExceptions.cs) 
will be added to the condition result's ***Exceptions*** collection, and processing continues.

At some point, the condition set will receive a condition result. This result contains a ***ResultChain*** property, which is a chain of all the condition 
results. The [ConditionSetResult](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/ConditionSetResult.cs) aggregates all failure messages and exceptions and adds them to its collections. Additionally, a condition set result has 
a property called ***PreviousSetResult***, which forms a result chain if more than one condition sets are evaluated. Finally, the rule result contains aggregated 
collections of all failure messages and exceptions, along with a ***SetResultChain*** property, allowing you to access details regarding condition set results and condition results.

### Enums in predicate lambda conditions

Currently enumerated types are not directly supported within a predicate lambda expression. The workaround is to use **'ToString()'** on the enumerated type and test against the enumerated 
types descriptive name. There is however one benefit to this, its easier to read in the JSON files. 
```c#
public enum CustomerType : int
{
    Ordinary   = 0,
    Student    = 1,
    Pensioner  = 2,
    Subscriber = 3
}

var customerCondition = new PredicateCondition<Customer>("TypeCondition", c => c.CustomerType.ToString() == "Subscriber", "You need to be a subscriber to access this section");
```

### Multi-tenant aware applications

When creating a rule, you can assign a string value to the ***TenantID*** property, which by default is set to **'All_Tenants'**. Once set, you can specify this 
property value when requesting a rule to be evaluated from the condition engine, especially if you have specific rules for specific tenants.

**Note:** The condition engine uses the combination of the rules ***Name***, ***TenantID*** and ***CultureID*** property values when building a 
key or its internal cache. By default the value of the ***CultureID*** property is set to ***'en-GB'***

Likewise, when creating instances of the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) class, which holds an array of [DataContext](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) instances, it's important to note that the rule's ***TenantID*** 
property value is assigned to the ***TenantID*** property of its optional event. Similarly, the condition data's ***TenantID*** property value is assigned 
to its optional event. The reason for not using the same TenantID property is that you could create a rule with conditions that is used for 'All_Tenants', 
but with the data being supplied per tenant.

**Note:** You can see a working examples using the ***TenantID*** property in the demo project area [07 - Tenants and Culture/7a-Tenants-And-Culture](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/07%20-%20Tenants%20and%20Culture/7a-Tenants-And-Culture.cs).

### Failure message languages

The Conditionals library itself is not culture-aware. However, when creating a rule, you can assign a string value to the ***CultureID*** property. 
This value may be used to create rules with condition expressions specific to a country, or to create rules with conditions containing failure 
messages in different languages. By default the value of ***'en-GB'*** is assigned.

This ***CultureID*** property can then be used when specifying a rule to be evaluated. For example, a rule that may have failure messages in French may be 
stored within the condition engine and then found and evaluated using its ***Name***, ***TenantID***, and ***CultureID*** property values.

**Note:** The condition engine uses the combination of the aforementioned properties to build a key for its internal cache.

```c#
var result = await conditionEngine.EvaluateRule<None>("FrenchRule", conditionData, CancellationToken.None, null, "All_Tenants", "fr-FR");
```
**Note:** You can see a working example with the **CultureID** property set to en-US in the demo project area [07 - Tenants and Culture/7a-Tenants-And-Culture](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/07%20-%20Tenants%20and%20Culture/7a-Tenants-And-Culture.cs).


### Failure message replacement values
Conditions are required to have a failure message associated with them. These messages can contain property replacement tokens embedded within them, allowing 
you to replace the token with the value of the property used during the evaluation, should a failure occur.

The format of the replacement is ``@{PROPERTYNAME}`` where PROPERTYNAME is the name of the property on the data context that you would like to be replaced 
with the property value. You can also have replacements on nested object properties for example if the data context has an Address object as a property and 
you wanted to replace the Address's Town property then the token would be `@{Address.Town}`.

**Note:** You can see a working example in the demo project area [01 - Contexts/1c-SampleOrders-Named-Data-Contexts](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/01%20-%20Contexts/1c-SampleOrders-Named-Data-Contexts.cs).


### Using the builders and/or static methods

#### [EventDetails](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventDetails.cs)

The constructor of the [EventDetails](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/EventDetails.cs) class is not accessible, so you have to use the static **Create&lt;TEvent&gt;** method. Here, **TEvent** represents the 
type of event that is to be created, derived from either [RuleEventBase&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/RuleEventBase%5BT%5D.cs) or [ConditionEventBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/ConditionEventBase%5BT%5D.cs). The type parameter **T** in the [RuleEventBase&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/RuleEventBase%5BT%5D.cs) class represents the 
rule result return type, while the type parameter **TContext** in the [ConditionEventBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/ConditionEventBase%5BT%5D.cs) class represents the data type of the condition and evaluation data.

For example creating an rule event that will be raised on a failing rule evaluation: 
```c#
var eventRule = EventDetails.Create<CheckTotalRuleEvent>(EventWhenType.OnFailure));
```

**Note:** You can see a working example in the demo project area [03 - Events](https://github.com/code-dispenser/Conditionals/tree/main/Demos/Conditionals.Core.ConsoleDemos/Areas/03%20-%20Events). 

#### [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs)

In order to evaluate a condition, the appropriate data needs to be provided by passing in an instance of the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) class. This class holds an array of 
[DataContext](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) objects for all of the conditions to be evaluated. To simplify the creation of an instance of the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) class when only one data object 
is required, you can use the static **SingleContext** factory method as shown below:
```c#
var conditionData = ConditionData.SingleContext(applicantData!);//equivalent to: new ConditionData(new DataContext[] { new DataContext(Data:applicantData!, ConditionName:"") });
```
**Note:** You can see a working example in the demo project area [01 - Contexts/1a-StoreCardApplication-Single-Data-Context](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/01%20-%20Contexts/1a-StoreCardApplication-Single-Data-Context.cs) 

#### [ConditionDataBuilder](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Builders/ConditionDataBuilder.cs)

When you have a rule with many conditions, using the [ConditionDataBuilder](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Builders/ConditionDataBuilder.cs) class, can make the code more readable, and simplify the creation of the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) with its array of [DataContext](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) instances.

To evaluate conditions, you need to provide the appropriate data by passing in an instance of the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) class. This class holds an array of [DataContext](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) 
objects. These [DataContext](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) instances can then be inspected to match on the data type required by the condition or by matching on both the condition's name and 
the data type. This is useful for when you have rules that make comparisons using two different instances of the same data type. 

When using the [ConditionDataBuilder](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Builders/ConditionDataBuilder.cs), you can add data for specific conditions using the ***AddForCondition*** or ***AndForCondition*** methods. Alternatively, you 
can specify that the data can be used for any condition requiring the same data type by using the ***AddForAny*** or ***AndForAny*** methods. Once you've added all 
the required data instances, you can finalise and create the [ConditionData](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/AllSimpleTypes.cs) object by calling the ***Create*** method. This method also allows you to optionally set
the value for the ***TenantID*** property, which by default is **'All_Tenants'**.

```c#
var conditions = new PredicateCondition<Customer>("AgeCondition", c => new DateTime(c.DOB.Year, c.DOB.Month, c.DOB.Day).AddYears(18) < DateTime.Now, "You must be over 18 to apply")
                    .AndAlso(new PredicateCondition<Address>("CountryCondition", a => a.Country == "United Kingdom", "You must be a resident of the United Kingdom"))
                    .AndAlso(new PredicateCondition<OrderHistoryView>("OrderCondition", o => o.TotalOrders >= 5, "You must have made at least five purchases against your account"));
/*
    * conditions form boolean expression pairs that short-circuit using AndAlso (&&) or OrElse (||) i.e the above nesting has a left and right, with the left having a left and right
    * ((AgeCondition AndAlso CountryCondition) AndAlso OrderCondition). There can be any depth of these pairings which will be shown/discussed later.
*/ 
        
var storeCardRule = new Rule<None>("StoreCreditCardRule",None.Value,new ConditionSet<None>("ApplicantRequirements",None.Value,conditions));

/*
    * We need three separate data contexts for this rule so we will use the ConditionDataBuilder for readability. As there are three separate data types and only a single instance of each
    * we do not need to match the instance of a type to a condition by name, the AddForAny/AndForAny methods are fine. However, you could if you so wish use the 
    * AddForCondition or AndForCondition methods and specify the condition name that the data is for.
*/
  
var customerID = 2;//Choose customer with ID 1,2,3, or 4
var conditionData = ConditionDataBuilder.AddForAny(DemoData.GetAddress(customerID))
                                            .AndForAny(DemoData.GetOrderHistory(customerID))
                                                .AndForAny(DemoData.GetCustomer(customerID))
                                                    .Create();

/*
    * The above could be written as
    * var conditionData = new ConditionData(new DataContext[] {new DataContext(Data: DemoData.GetAddress(customerID),ConditionName: ""),
    *                                                          new DataContext(DemoData.GetOrderHistory(customerID)),
    *                                                          new DataContext(DemoData.GetCustomer(customerID)) });                                                         
    * or
    * var conditionData = new ConditionData([new(DemoData.GetAddress(customerID)), new(DemoData.GetOrderHistory(customerID)), new(DemoData.GetCustomer(customerID))])
*/
```
Please see the examples in the demo project area [01 - Contexts/1b-StoreCardApplication-Multiple-Data-Contexts](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/01%20-%20Contexts/1b-StoreCardApplication-Multiple-Data-Contexts.cs) and [01 - Contexts/1c-SampleOrders-Named-Data-Contexts](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/01%20-%20Contexts/1c-SampleOrders-Named-Data-Contexts.cs) 

### Rule chaining

The library also contains a static class called [RuleResultExtensions](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Extensions/RuleResult%5BT%5DExtensions.cs), which defines extension methods to enable the chaining of [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) instances. These methods 
allow you to evaluate a rule and then, depending on the result, evaluate another rule, and so forth. During this process, you can also perform Tee actions (Action&lt;RuleResult&lt;T&gt;&gt;) 
that can access the current rule result, perform some processing, and forward the result to the next item in the chain. To access these methods add the following 
using statement: `using Conditionals.Core.Common.Extensions;`

The [RuleResult&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Common/Models/RuleResult%5BT%5D.cs) class has a ***PreviousRuleResult*** property that is utilised during chaining. This property is set on each rule result after each rule has been evaluated. 
As a result, the final rule result will give you access to the full evaluation path of each rule in the chain.

These extension methods come in both Task and non Task variants so you can chain directly from an awaited evaluation such as:

```c#
var finalResult = await _conditionEngine.EvaluateRule<None>("DeviceHealthRule", primaryProbeData)
						.OnFailure("DeviceHealthRule", _conditionEngine, secondaryProbeData)
							.OnSuccess("SomeOtherRule", _conditionEngine, otherRuleData);

/*
    If the first rule fails, the OnFailure method is run, if that fails then the final OnSuccess is skipped 
    otherwise that is run, however if the first rule succeeds the OnFailure is skipped and the final OnSuccess is run.
*/
```
Chains can be of any length as well as being nested to avoid some nuances that can occur when chaining with multiple rule evaluations and actions.
Its important to remember that the rule result flows to the end.

The extension methods are used throughout the demo project, but in order to understand the nuance of chaining please see the demo in the area
[05 - Chaining/5a-Chaining-Rule-Results](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/05%20-%20Chaining/5a-Chaining-Rule-Results.cs).

