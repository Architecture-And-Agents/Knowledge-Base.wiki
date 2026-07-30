## Overview

In order to better track the origin of any automated emails, each email must carry metadata identifying which flow sent it. A global environment variable is provided for this purpose, containing an HTML code snippet. This snippet should be dynamically adjusted and then added at the bottom of the body of every email action in every workflow created.

The snippet informs the recipient that the email is system generated, and contains placeholders for the workflow ID and the environment ID — both are required, as the same workflow ID can exist across different environments. This information can then be used to trace an email back to the workflow that sent it.

## References

Adding the Email Disclaimer to a Power Automate Send Email Action.mp4

## Process

- Create a new Environment Variable:
    - Display Name: `GLOBAL | Email Disclaimer` 
    - Data Type: `Text`
    - Description: `This EV contains an email disclaimer in HTML which should be inserted at the end of the body of every email sent via Power Automate. It allows easier tracking of the source of the email.`
    - Default Value: `<div   style="border-top: 3px solid #09213f; width: 100%; margin-bottom: 8px" ></div> <div   style="     font-style: italic;     font-family:       Segoe UI,       Arial,       sans-serif;     font-size: 12px;   " >   This is a system-generated email, please do not reply.   Environment ID: {{ENV_ID}}   Flow ID: {{FLOW_ID}} </div>`
- Navigate to the Power Platform solution currently under development.
- Add the `GLOBAL | Email Disclaimer` environment variable to the solution.
- Publish all solution customizations.
- Add a Compose action named `Email Disclaimer` and set the value to:

```text
@{replace(replace(parameters('GLOBAL | Email Disclaimer (bpl_GLOBALEmailDisclaimer)'), '{{FLOW_ID}}', workflow()?['tags']?['logicAppName']), '{{ENV_ID}}', workflow()?['tags']?['environmentName'])}
```
- Add an (Office 365 Outlook) **Send an email** action to the workflow under development, following the construct described on the **Cloud Flow Construct** page.
- In the body section, switch to code mode and add the output of the Compose action beneath the prefilled code, separated by a line break:

```html
<p><br></p>
```

![Screenshot of the Email Disclaimer Compose action and the email body in code mode, showing the Compose output appended beneath the prefilled code](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/EmailDisclaimerComposeAction.png)

## Result

The end result is a traceable email:

![Screenshot of a received email showing the rendered disclaimer footer](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/EmailDisclaimerExample.png)