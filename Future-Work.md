for testing: we need more automated test procedure for actually reading CAN      
data. Hook up passthrough or loopback and run it, and it should confirm.         
                                                                                 
* Convert VehicleManager -> Apps and AbstractQueued... to use EventBus - it's    
not really VehicleMessage specific                       
* TODO Android library concepts description on openxcplatform.com is out of date. Need to update and add more diagrams
* TODO Accept the reality of special functions in the VehicleService for each interface. The coercion of parameters into the 'resource' argument is confusing. Could the Network interface be pulled out to apps?                        
* Add Android support all control commands.                                      
* Make arch diagram of VI firmware modules.                                      
* Add commands to reset bus config, CAN messages, CAN signals and recurring      
diagnostics requests.                                                            
* need a dashboard tool to run on laptop that combines passthrough firmware      
with config files                                                                
* Add a control command to change payload format on the fly                      
* Move default payload format config control to firmware config file, and allow  
overriding it directly from the command line with openxc-generate-firmware-code  
* add log level and the ability to control on the fly 