<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/Conditionals/main/Assets/icons-64.png" align="center" height="48px"> Section summary. 
</h3>

This section of the wiki provides some general details regarding the JSON used for the rules. As stated in other areas of the wiki, the simplest way to create the JSON 
is by coding the rule and then using the [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) **ToJsonString** method to get a JSON-formatted string, which can then be saved to a file or a database.

It is also much simpler to create a rule in code, test it, and then output it as JSON, editing the properties when necessary, than it is to create 
the JSON manually. Please see the demo project area [04 - Json Rules/4a-Output-To-Json](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/04%20-%20Json%20Rules/4a-Output-To-Json.cs) for details.

A [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) is comprised of one or more [ConditionSet&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ConditionSet%5BT%5D.cs), each containing a ***BooleanConditions*** property of type [BooleanConditionBase](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/BooleanConditionBase.cs), which contains a 
tree of [Condition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/Condition%5BT%5D.cs) items. The derived classes [PredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs), [CustomPredicateCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/PredicateConditions%5BT%5D.cs), [CustomCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/CustomConditions%5BT%5D.cs), and [RegexCondition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/RegexCondition%5BT%5D.cs) are **not** 
featured, as they were used instead of a large number of overloads that otherwise would have been required on the [Condition&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/Condition%5BT%5D.cs) class.

### JSON properties at the Rule level
```
"RuleName"          : string   // required
"TenantID"          : string   // optional, can be omitted, defaults to "All_Tenants"
"CultureID"         : string   // optional, can be omitted, defulats to "en-GB"
"FailureValue"      : object   // required
"IsDisabled"        : boolean  // optional, can be omitted, defaults to false
"ValueTypeName"     : string   // required
"RuleEventDetails"  : object   // optional, can be omitted, defaults to null
"ConditionSets"     : array    // required, array of condition sets

/*
	* When no rule result success or failure value is needed use the None type.
	* For this the ValueTypeName would be "None"
	* And the failure value would be "{}"
*/

```
The following is a code snippet is the rule section part of the JSON from the [NestedConditionRule.json](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/JsonRules/NestedConditionRule.json) file within the demo project:
```json
{
    "RuleName": "NestedConditionRule",
    "TenantID": "All_Tenants",
    "CultureID": "en-GB",
    "IsDisabled": false,
    "FailureValue": {},
    "ValueTypeName": "None",
    "ConditionSets": []
}
```

### JSON properties at the ConditionSet level
```
"ConditionSetName"  : string   // required
"SetValue"          : object   // required, ensure its the same data type as the rule
"BooleanConditions" : ojbect   // required 
```
**Note:** The ***BooleanConditions*** property is the tree of conditions

### JSON properties at the BooleanCondition level

#### For a single condition

When there is just a single condition there is no tree of operands and operators so we just use the condition properties directly, omitting
the ***Operator***, ***LeftOperand*** and ***RightOperand*** properties that would normally contain these condition properties.

```
"ConditionName"         : string   // required
"ContextTypeName"       : string   // required
"ExpressionToEvaluate"  : string   // required
"FailureMessage"        : string   // required
"EvaluatorTypeName"     : string   // required
"ConditionType""        : string   // required,
"AdditionalInfo"        : object   // optional, defaults to any empty Dictionary<string,string>
"ConditionEventDetails" : object   // optional defaults to null
```

The following code snippet is the condition set section of the JSON from the [DiscountRule.json](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/JsonRules/DiscountRule.json) file within the demo project:
```json
"ConditionSets": [
    {
        "SetName": "StudentRate",
        "SetValue": 0.10,
        "BooleanConditions": {
            "ConditionName": "IsStudent",
            "ContextTypeName": "Conditionals.Core.ConsoleDemos.Common.Models.Customer",
            "ExpressionToEvaluate": "c =\u003E (c.CustomerType.ToString() == \u0022Student\u0022)",
            "FailureMessage": "Customer @{CustomerName} is not a student",
            "EvaluatorTypeName": "PredicateConditionEvaluator",
            "ConditionType": "LambdaPredicate",
            "AdditionalInfo": {},
            "ConditionEventDetails": {
                "EventTypeName": "Conditionals.Core.ConsoleDemos.Areas.JsonRules.CustomerConditionEvent",
                "EventWhenType": "OnSuccessOrFailure"
            }
        }
    },
```
**Note** The above JSON was written using escaped characters so the greater than angle bracket and speech marks were escaped (&gt; \u003E and " \u0022 ).

The following is the JSON that would be output for the probe rule that uses a custom condition and the AdditionalInfo property, from the demo project [02 - Conditions/2d-Custom-Conditions](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/Areas/02%20-%20Conditions/2d-Custom-Conditions.cs):
```json
{
  "RuleName": "ProbeRule",
  "TenantID": "All_Tenants",
  "CultureID": "en-GB",
  "IsDisabled": false,
  "FailureValue": {},
  "ValueTypeName": "None",
  "ConditionSets": [
    {
      "SetName": "ProbeSet",
      "SetValue": {},
      "BooleanConditions": {
        "ConditionName": "ProbeValueCondition",
        "ContextTypeName": "Conditionals.Core.ConsoleDemos.Common.Models.Probe",
        "ExpressionToEvaluate": "CalibrationTest",
        "FailureMessage": "Probe outside of expected norm",
        "EvaluatorTypeName": "ProbeConditionEvaluator",
        "ConditionType": "CustomExpression",
        "AdditionalInfo": {
          "MeanValue": "50",
          "MinValue": "20",
          "MaxValue": "80"
        }
      }
    }
  ]
}
```

#### For a tree of conditions

When you have more than one condition, you need to supply an ***Operator*** property, a ***LeftOperand*** property, and a ***RightOperand*** property to the ***BooleanConditions*** property. 
Each ***LeftOperand*** and ***RightOperand*** themselves contain the aforementioned three properties (operator and operands). This is recursive until you do not have an operand. At that point, 
you add the condition's properties as described in the section 'For a single condition' above to the operand.

```
"Operator"      : string  // required, either "AndAlso" or "OrElse" case sensitive
"LeftOperand"   : object  // required
"RightOperand"  : object  // required
```
Below is the full [NestedConditionRule.json](https://github.com/code-dispenser/Conditionals/blob/main/Demos/Conditionals.Core.ConsoleDemos/JsonRules/NestedConditionRule.json) from the demo project:

```json
{
    "RuleName": "NestedConditionRule",
    "TenantID": "All_Tenants",
    "CultureID": "en-GB",
    "IsDisabled": false,
    "FailureValue": {},
    "ValueTypeName": "None",
    "ConditionSets": [
        {
            "SetName": "NestedConditionSet",
            "SetValue": {},
            "BooleanConditions": {
                "Operator": "OrElse",
                "LeftOperand": {
                    "Operator": "AndAlso",
                    "LeftOperand": {
                        "ConditionName": "ConditionOne",
                        "ContextTypeName": "Conditionals.Core.ConsoleDemos.Common.Models.Customer",
                        "ExpressionToEvaluate": "c =\u003E (c.CustomerID == 101)",
                        "FailureMessage": "Failed customer number condition",
                        "EvaluatorTypeName": "PredicateConditionEvaluator",
                        "ConditionType": "LambdaPredicate",
                        "AdditionalInfo": {}
                    },
                    "RightOperand": {
                        "ConditionName": "ConditionTwo",
                        "ContextTypeName": "Conditionals.Core.ConsoleDemos.Common.Models.CustomerAccount",
                        "ExpressionToEvaluate": "a =\u003E (a.AccountNo \u003E 5555)",
                        "FailureMessage": "Failed account number conditions",
                        "EvaluatorTypeName": "PredicateConditionEvaluator",
                        "ConditionType": "LambdaPredicate",
                        "AdditionalInfo": {}
                    }
                },
                "RightOperand": {
                    "Operator": "AndAlso",
                    "LeftOperand": {
                        "ConditionName": "ConditionThree",
                        "ContextTypeName": "Conditionals.Core.ConsoleDemos.Common.Models.Address",
                        "ExpressionToEvaluate": "a =\u003E (a.Country == \u0022United Kingdom\u0022)",
                        "FailureMessage": "Failed the country condition",
                        "EvaluatorTypeName": "PredicateConditionEvaluator",
                        "ConditionType": "LambdaPredicate",
                        "AdditionalInfo": {}
                    },
                    "RightOperand": {
                        "ConditionName": "ConditionFour",
                        "ContextTypeName": "Conditionals.Core.ConsoleDemos.Common.Models.OrderHistoryView",
                        "ExpressionToEvaluate": "o =\u003E (o.TotalOrders \u003E= 5)",
                        "FailureMessage": "Failed the total order condition",
                        "EvaluatorTypeName": "PredicateConditionEvaluator",
                        "ConditionType": "LambdaPredicate",
                        "AdditionalInfo": {}
                    }
                }
            }
        }
    ]
}
```
As described in main areas & components section of the wiki, if the [condition precedence printer](https://github.com/code-dispenser/Conditionals/wiki/Main-areas-&-components#conditionprecedenceprinter) was supplied with the conditions that formed the above JSON ***BooleanConditions*** the output (using the condition names only option)
would produce: **((ConditionOne AndAlso ConditionTwo) OrElse (ConditionThree AndAlso ConditionFour))**.

### ValueTypeName, ContextTypeName & EventTypName properties

#### ValueTypeName

The ***ValueTypeName*** property holds the name of the system type that is used used for the value type of the success or failure value of a rule. It is employed as the type parameter for both the [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) and [ConditionSet&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Conditions/ConditionSet%5BT%5D.cs) classes.

The [ConditionEngine](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Engine/ConditionEngine.cs) provides two methods for ingesting JSON data. The first method, **IngestRuleFromJson&lt;T&gt;**, expects a type parameter **T** and is used to ingest JSON data while specifying the type explicitly.

The second method, **IngestRuleFromJson**, inspects the ***ValueTypeName*** property from the supplied JSON to determine the appropriate type. If a property value is found, it 
appends "System" to the value and attempts to retrieve the corresponding system type using: `Type.GetType($"System.{valueType}", false, true)`.

Both of the previously mentioned methods add the rule to the condition engine's internal cache. Additionally, there is a third method on the condition engine called 
**RuleFromJson&lt;T&gt;**, which expects a type parameter. Unlike the other methods, this one does not add the rule to the cache. Instead, it converts the JSON into a 
[Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) instance and returns it.

### ContextTypeName

The ***ContextTypeName*** property is used by the condition and its associated evaluator. Internally, both the full type name and the fully qualified type names are employed. When dealing with 
JSON, you have the flexibility to use either the full type name, which is the default output by the [Rule&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Rules/Rule%5BT%5D.cs) **ToJsonString** method, or a derivative of it.

For instance, in the provided JSON, some conditions use *'Conditionals.Core.ConsoleDemos.Common.Models.Customer'* for their ***ContextTypeName*** property. This 
full type name is unique, and during the JSON conversion process, only one Customer object would be found. In such cases, since there is only one Customer object 
in the assemblies, you could reduce this to just *'Models.Customer'* or simply *'Customer'*. The key point here is that you do not need to reference the full type name. As long as the system can find the type and the properties on that type match what the condition and evaluators expect, it's acceptable.

If the system finds more than one type, it will take the first one, which may or may not be correct. The following code is used for the match on its internal list of assemblies:
```c#
var assemblyQualifiedName = assemblyTypeNames.Where(t => t.fullName.EndsWith(contextSearchName!)).FirstOrDefault().assemblyQualifiedName ?? String.Empty;
```

#### EventTypeName

The ***EventTypeName*** property holds the value of the type of event associated with either the rule or condition ***EventDetails*** property. 
Similar to the ***ContextTypeName***, you do not need to use the full type name. The system attempts to match not only based on the name but 
also filters the types within the assemblies by those derived from either [RuleEventBase&lt;T&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/RuleEventBase%5BT%5D.cs)  or [ConditionEventBase&lt;TContext&gt;](https://github.com/code-dispenser/Conditionals/blob/main/Source/Conditionals.Core/Areas/Events/ConditionEventBase%5BT%5D.cs).

In one of the examples above, an ***EventTypeName*** had the value of *"Conditionals.Core.ConsoleDemos.Areas.JsonRules.CustomerConditionEvent"*. This 
could have been reduced to just *"CustomerConditionEvent"*. The matching logic, excluding the aforementioned filter, is the same as for the context 
type name.