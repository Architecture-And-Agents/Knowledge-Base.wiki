The following process is to be followed whenever a new Canvas Application needs to be created
	
1. Create new Canvas Application (via a new solution)
2. Adjust Settings - [Canvas App Settings](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Application-Settings)
3. Add Formula Code - [Canvas App (Named) Formulas](https://github.com/Architecture-And-Agents/Knowledge-Base/wiki/Canvas-Applications-(Named)-Formulas)
4. Add the flow GLOBAL | GET Environment Variables for Canvas App
5. Set the theme - [Modern controls and themes]()
6. Name the first screen as Loading Screen
7. Import the [App_Loading]() component from the Buckeye Component Library and add the following to the HTML Text Property
		
`$"<center><b>Loading the {ApplicationName}</b>"`

8. Add a button and name it `btn_LoadingCode`
    1. Text - Loading Code
    2. Layout Text only
    3. Width 150, Height 50
    4. X - 20, Y - App.Height - Self.Height - 20
    5. OnSelect :
		
```
		/** 
		        Insert all code required for initialization here. 
		        Once it has been run, the screen will auto navigate to the Home Screen
		        **/
		Set(
		    varEnvironmentVariables,
		    'GLOBAL|GetEnvironmentType'.Run()
		);
		Set(
		    varEnvironmentType,
		    varEnvironmentVariables.environment_type
		);
		Set(
		    varIsMobile,
		    Host.OSType in [
		        "iOS",
		        "Android"
		    ]
		);
		//Navigate('Home Screen',ScreenTransition.Fade);
```
		
> N.B. Don't forget to un-comment the Navigate function when the application is ready
		
9. Add a new screen and name it Home Screen
10. Add the following Buckeye components
    1. [Buckeye_MobileNavigation_Collapsible Component]()
    2. [Buckeye_MobileNavigation_Collapsible Component]()