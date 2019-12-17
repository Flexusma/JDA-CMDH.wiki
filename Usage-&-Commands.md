# Commands In JDA-CMDH are very similar to those of JDA-Utilities:
The JDA-CMDH command is a class, which extends the Command object.

Classes created inheriting this class gain the unique traits of commands operated using the Commands Extension.
Using several fields, a command can define properties that make it unique and complex while maintaining a low level of development. All Commands extending this class can define any number of these fields in a object constructor and then create the command action/response in the abstract execute(CommandEvent event) body:

```java
public class ExampleCmd extends Command
{
    public ExampleCmd()
    {
        this.name = "example";
        this.botPermissions= new Permission[]{"test","demo"};
        this.guildOnly=false;
        this.help = "gives an example of commands do";
    }

    @Override
    protected void execute(CommandEvent event)
    {
        event.reply("Hey look! This would be the bot's reply if this was a command!");
    }
}
```



## The CommandListener
The CommandListener is a suite and framework for easy creation and implementation of Commands.

### Building a CommandListener

Firt build the CommandInitBuilder with all required attributes:

```java
CommandInitBuilder cbuilder = new CommandInitBuilder()
//This is the minimal level of logged events to be displayed. Can be INFO, WARN, DEBUG, ERROR.
    .logLevel(LogType.WARN),
//This is the Database initialization, currently using mysql
    .database(new Database("jdbc:mysql://mydomain.com/mydatabase"","MyDatabaseUsername","MyDatabasePassword")),
//Preferences for the CommandListener instance (contains prefix, etc.) The default prefix is "!"
    .preferences(new CommandPreferences()),
//Here you need to define all of your command classes
    .commands(
        new Hello(),
        new TestCommand()
     );
 

```

A CommandListener is added to the JDABuilder as a Listener.

```java
JDABuilder jdaBuilder = new JDABuilder(AccountType.BOT)
.addEventListener(cbuilder.build());
//After this, all the command related stuff will be handled by CommandClient. 
//You can always access the Bot via its @mention!
```

If you want more functionality, you can still override normal JDA events, simply by not calling .build() and changing the following:
```java
       CommandListener cmdListener = new CommandListener(cmdBuilder){
            @Override
            public void onWantedEvent(@Nonnull WantedEvent event) {
                super.onWantedEvent(event);
            }
        };
```

and then buildinng JDA with:

```java
JDABuilder jdaBuilder = new JDABuilder(AccountType.BOT)
.addEventListener(cmdListener);
//After this, all the command related stuff will be handled by CommandClient. 
//You can always access the Bot via its @mention!
```

NOTE: There are some common mistakes and misconceptions regarding how to implement the built CommandListener into an instance of JDA.

> It must be added to JDA as a listener manually.

> There is not "magic" that occurs when you create a CommandListener. It returns a CommandListener which is like any other EventListener and must be added to an instance of JDA.

> It must be added before a ReadyEvent is fired or there could be errors.

> This is because some implementations of certain constants or functions happen onReady and if the CommandListener is added to JDA after it is ready, these constants and functions will remain unimplemented.

> This can easily be avoided by always adding the built CommandClient to an instance of JDABuilder before either JDABuilder#buildBlocking() or JDABuilder#buildAsync() is called!
