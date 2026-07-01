Every Power Automate Cloud Flow should be built to best practice and to make sure that we incorporate the correct levels of protection and monitoring that we can. To achieve this, we utilize the Scope Action and apply the **Try, Catch, Finally Methodology**. The way every flow should be constructed is shown in the **GLOBAL | Example Flow Construct | Power Automate** that is available in the **Environment_Configurator solution**. Screen shots are also shown below.

## References
[Reference for functions in workflow expressions - Azure Logic Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference#workflow)

[Employ robust error handling - Power Automate | Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/error-handling)

### Overview and completion steps

- Each flow should obviously start with a trigger, 
- All variables should then be initialized (and name correctly e.g. Initialize IsUserAdmin instead of 'Initialize variable',
- In the Buckeye Flow Construct, another String variable of FlowStatus is initialized
    - This is used in the catch scope (explained below) so that we can ensure the flow is terminated with the correct status

![Screenshot of initializing the FlowStatus Variable](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/InitializeFlowStatus.png)

- At buckeye, we also have an email disclaimer which will be added as a footer to every automated email. This allows better tracking of which solution the email belonged to if there is an issue in the future. 
	
**The Email Disclaimer action is only required if your flow sends any emails.**

``@{replace(replace(parameters('GLOBAL | Email Disclaimer (bpl_GLOBALEmailDisclaimer)'), '{{FLOW_ID}}', workflow()?['tags']?['logicAppName']), '{{ENV_ID}}', workflow()?['tags']?['environmentName'])}``

![Screenshot of the Compose Email Disclaimer action ](![Screenshot of initializing the FlowStatus Variable](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/ComposeEmailDisclaimer.png)

- 3 Scope actions should then be added and named:
    - Try
    - Catch
    - Finally

``N.B. Be conscious of your actual need for variables and whether they will indeed vary, or whether you just need a static value. Variables can cause limitations and diminish performance if they are used within loops etc. try using a compose action if you can. If you need to get an array from a loop, you can still use a compose action and apply the [Pieter method](https://sharepains.com/2020/03/11/pieters-method-for-advanced-in-flows/).``

![Screen Shot of the Flow Construct](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowConstruct.png)

### The Try Scope
All of your working flow should be added to the Try scope. If any part within that then fails, it will fail the whole scope and allow you to 'catch' this issue in your next step.

``The screen shot below shows a send email action in the Scope for demonstrative purposes but this will segway into your awareness of the requirement details on the **Automated Emails** page.``

![Screen Shot of the try Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowTryExpanded.png)

### The Catch Scope
Configure run after for the Catch scope to process only when the Try scope has failed. 

![Screen Shot of the Catch Scope Configuration](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/CatchScopeConfigureRunAfter.png)

Within the Catch Scope you will need to add three actions:
- A Filter Array Action named Filter Try Results for Failed Action
    - From: ``@{result('Try')}``
    - Change the action to 'Edit in advanced mode and add ``@equals(item()?['status'], 'Failed')``
- A compose named Try Failed Result Details and contains the expression ``@{first(body('Filter_Try_Results_for_Failed_Action'))}``
    - This will capture the failed action result in a single object
- A run child flow action named Run GLOBAL | Flow Failure Notification for the flow GLOBAL | Flow Failure Notification which holds the following parameters
    - Flow ID: ``@{workflow()?['name']}``
	- Run ID: ``@{workflow()['run']['name']}``
    - Flow Name: ``@{workflow()?['tags']?['flowDisplayName']}``
    - Error: ``@{outputs('Try_Failed_Result_Details')?['Code']}-@{outputs('Try_Failed_Result_Details')?['Status']}-@{outputs('Try_Failed_Result_Details')?['name']}``
    - ErrorDetails: ``@{outputs('Try_Failed_Result_Details')?['error']?['message']}``
    - Flow Failure Date Time: ``@{utcNow()}``
- A Set Variable action 

``All of these can be copied and pasted straight into your child flow action``

![Screen shot of the Catch Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowCatchExpanded.png)

### The Finally Scope

Configure the Finally scope to run at all times i.e. if the Catch step is:
- Successful,
- Has failed,
- Is skipped, or
- Has timed out

![Screen Shot of the Finally Scope Configuration](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FinallyScopeConfigureRunAfter.png)

You may need to add further outputs to pass back to a Application or a Parent Flow but you must always include the Flow detail so that it can be linked with any Parent Flows or to provide this detail to a Power App.

- Child flow: ``@{concat('https://make.powerautomate.com/environments/', workflow()?['tags']['environmentName'], '/flows/', workflow()?['name'], '/runs/', workflow()?['run']['name'])}``

![Screen Shot of the Finally Scope](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowFinallyExpanded.png)

``If you are creating a child flow, it is good practice to add a parameter of the same expression in your child flow trigger so that the child flow has an internal record of the parent flow that triggered it.``

### Terminate
Because the last action in the flow (the 'Finally' Scope) will succeed, the overall result of the flow will always be a success. By adding a terminate at the end with the FlowStatus variable, this should give a true reflection when reviewing all runs in power automate.

- The variable is initialized with **Succeeded** i.e. if it succeeds this will be the Terminate Status.
- If the Catch Scope is triggered (something fails) the variable will be adjusted to **Failed** ergo making the Terminate Status the same.

![Screen Shot of the terminate Action](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/FlowTerminateExpanded.png)