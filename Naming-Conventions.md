I adopt Microsoft's recommended naming convention for the Power Platform.

## Solution Name
`<<Department Code>>-<<Solution Full Name>>`

`LEG | Contract Lifecycle Management System`

## Application Name
`<<Department Code>>-<<Solution Abbreviation>>-<<Application Short Name>>`

`LEG-CLMS`

If the application is the primary object for the solution, there is no need to repeat the solution abbreviation as the application short name will be the same.

> Although this is a shortened version, within the `App.Formula` code there is a static value for the full Application Name which will be used within the application

## Power Automate Cloud Flow Name
`<<Department Code>> | <<Solution Abbreviation>> | <<Flow Name>>`
`LEG | CLMS | Update Master Record`

## Environment Variable
`<<Department Code>> | <<Solution Abbreviation>> | <<Variable Type>> | <<Variable Name>>`

`LEG | CLMS | Site`

`LEG | CLMS | Approvers List`

## Connection References
`<<Department Code>> | <<Solution Abbreviation>> | <<Connection>>`

`LEG | CLMS | SharePoint`

If an object type is not listed above and you need to include it in your solution, apply the naming convention:
`<<Department Code>> | <<Solution Abbreviation>> | <<Object Name>>`