see https://discord.js.org/#/docs/main/stable/class/Client for things not listed here

# Properties:
`Bot.client`: the Discord.Client object that this bot uses  
`Bot.prefix`: the prefix  
`Bot.modules`: the modules this bot has loaded  

# Methods
`constructor(?Object|?Discord.ClientOptions options, ?string modulePath)`: the constructor  
`addModule(DiscMod.Module module)`: load a module directly, useful if you defined a module in the same script as the bot  
`emit (string event, any[] ...args`: emit an event with ...args as the parameters for the callbacks  
`setPrefix(string prefix)`: set the prefix for the bot, for use when emitting the `command` event  

# Events
`command`: triggered when there is a message and starts with the prefix set to the bot  