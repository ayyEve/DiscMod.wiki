# Properties
`eventEmitter: EventEmitter`: The emitter for this module  
`name: string`: the name of this module  
`enabled: boolean`: whether the module is enabled or not (yes by default, useful if module relies on api keys, which are not present)  
`help: string`: the string returned when the help command is run (not currently used)  
`description: string`: a brief description of the module (also not currently used)  

# Methods
`addCommand(string name, function(Discord.Message) callback)`: Adds a command  
`emit (string event, any[] ...args)`: Emit event with ...args  
`on (string event, function(...any) callback)`: 

# Events
see https://github.com/ayyEve/DiscMod/wiki/Bot#events  