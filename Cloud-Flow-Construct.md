## Overview

Every Power Automate Cloud Flow should be built to best practice, incorporating appropriate levels of protection and monitoring. To achieve this, these standards use the Scope action to apply the [Try, Catch, Finally Methodology](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/The-Try,-Catch,-Finally-Methodology).

## References

[Reference for functions in workflow expressions - Azure Logic Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference#workflow)
[Employ robust error handling - Power Automate | Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/error-handling)

## Completion steps

- Each flow starts with a trigger.
- All variables are then initialized, and named correctly (e.g. `Initialize IsUserAdmin` rather than `Initialize variable`).
- This construct also initializes a String variable named `FlowStatus`.
   - This is used in the Catch scope (explained below) to ensure the flow terminates with the correct status.

![Screenshot of initializing the FlowStatus Variable](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/InitializeFlowStatus.png)

An email disclaimer is also added as a footer to every automated email. This allows better tracking of which solution an email belonged to if an issue arises later.

**The Email Disclaimer action is only required if your flow sends any emails.**

```text
@{replace(replace(parameters('GLOBAL | Email Disclaimer (bpl_GLOBALEmailDisclaimer)'), '{{FLOW_ID}}', workflow()?['tags']?['logicAppName']), '{{ENV_ID}}', workflow()?['tags']?['environmentName'])}
```

![Screenshot of the Compose Email Disclaimer action](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/ComposeEmailDisclaimer.png)

- Three Scope actions should then be added and named:
    - Try
    - Catch
    - Finally

> **Note:** Consider whether a variable is genuinely required and whether its value will actually vary, or whether a static value is sufficient. Variables can introduce limitations and diminish performance when used within loops. Use a Compose action where possible. To build an array from a loop, a Compose action can still be used by applying the Pieter method.

[The Pieter Method | SharePains](https://sharepains.com/2020/03/11/pieters-method-for-advanced-in-flows/)

![Screen Shot of the Flow Construct](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowConstruct.png)

### The Try Scope

All working flow logic should be added to the Try scope. If any part of it fails, the whole scope fails, allowing the issue to be caught in the next step.

> **Note:** The screenshot below shows a Send Email action within the scope for demonstration purposes. The full requirements for automated emails are covered on the **Automated Emails** page.

![Screen Shot of the try Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowTryExpanded.png)

### The Catch Scope

Configure Run After for the Catch scope so that it processes only when the Try scope has failed.

![Screen Shot of the Catch Scope Configuration](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/CatchScopeConfigureRunAfter.png)

The Catch scope requires three actions:

- A Filter Array action named `Filter Try Results for Failed Action`
    - From: ``@{result('Try')}``
    - Change the action to 'Edit in advanced mode' and add ``@equals(item()?['status'], 'Failed')``
- A Compose action named `Try Failed Result Details` containing the expression ``@{first(body('Filter_Try_Results_for_Failed_Action'))}``
    - This captures the failed action result in a single object.
- A Run Child Flow action named `Run GLOBAL | Flow Failure Notification` for the flow `GLOBAL | Flow Failure Notification`, which holds the following parameters:
    - Flow ID: ``@{workflow()?['name']}``
    - Run ID: ``@{workflow()['run']['name']}``
    - Flow Name: ``@{workflow()?['tags']?['flowDisplayName']}``
    - Error: ``@{outputs('Try_Failed_Result_Details')?['Code']}-@{outputs('Try_Failed_Result_Details')?['Status']}-@{outputs('Try_Failed_Result_Details')?['name']}``
    - ErrorDetails: ``@{outputs('Try_Failed_Result_Details')?['error']?['message']}``
    - Flow Failure Date Time: ``@{utcNow()}``
- A Set Variable action that sets `FlowStatus` to **Failed**
    - This ensures the flow terminates with the correct status. See [Terminate](#terminate).

> **Note:** All of these expressions can be copied and pasted straight into the child flow action.

![Screen shot of the Catch Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowCatchExpanded.png)

### The Finally Scope

Configure the Finally scope to run at all times, i.e. when the Catch step is:

- Successful,
- Has failed,
- Is skipped, or
- Has timed out

![Screen Shot of the Finally Scope Configuration](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FinallyScopeConfigureRunAfter.png)

Further outputs may be required to pass back to an application or a parent flow, but the flow detail must always be included so that it can be linked with any parent flows or provided to a Power App.

- Child flow: ``@{concat('https://make.powerautomate.com/environments/', workflow()?['tags']['environmentName'], '/flows/', workflow()?['name'], '/runs/', workflow()?['run']['name'])}``

![Screen Shot of the Finally Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowFinallyExpanded.png)

> **Note:** When creating a child flow, it is good practice to add a parameter with the same expression to the child flow trigger, so that the child flow holds an internal record of the parent flow that triggered it.

### Terminate

Because the last action in the flow (the Finally scope) will succeed, the overall result of the flow will always be reported as a success. Adding a Terminate action that uses the `FlowStatus` variable gives a true reflection of the outcome when reviewing all runs in Power Automate.

- The variable is initialized with **Succeeded**, i.e. if the flow succeeds, this will be the Terminate status.
- If the Catch scope is triggered (something fails), the variable is adjusted to **Failed**, making the Terminate status the same.

![Screen Shot of the terminate Action](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowTerminateExpanded.png)
