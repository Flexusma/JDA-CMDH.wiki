The first thing you want to do before instantiating your main JDA instance is to build your JDA-CMDH instance:

```java
CommandInitBuilder cmdBuilder = new CommandInitBuilder()
.logLevel(LogType.DEBUG)
.preferences(new Preferences())
.database(new Database("jdbc:mysql://myserver.com:3306/databasename", "Username","Password", "Table_name"))
.commands(
   new TestCommand1(),
   new TestCommand2()
);
```

***

Let's take a deeper look at what happens here:

## .LogLevel()


LogLevel description coming soon!
***
## .preferences()

With _.preferences()_ you set the main preference storage for your Bot. If you specify a Database, as shown in the next section, you can automatically store preferences for each Guild in your Database.

If you want to use this feature, make sure that your Preferences class:
1. Extends CommandPreferences class: `public class MyPreferences extends CommandPreferences`
2. Has **at least one** Constructor that contains all the variables you want to store in the Database + contains the default variables, that JDA-CMDH uses (marked in bold):
```java
    public Preferences(int lives, boolean on, String test, **String Prefix**, **int volume**){
        **super(Prefix,volume);**
        this.lives=lives;
        this.on=on;
        this.test=test;
    }
```

3. All of the variables you want to store automatically in the Database must be of a normal Java Datatype (Serialization not supported yet) and be public

You can pass any child of the CommandPreferences class here, an example could look like this:
(Preferences.class)
```java
public class Preferences extends CommandPreferences {

    public int lives = 100;
    public boolean on = false;
    public String test= "Test senctence";

    public Preferences(int lives, boolean on, String test, String Prefix, int volume){
        super(Prefix,volume);
        this.lives=lives;
        this.on=on;
        this.test=test;
    }
    public Preferences(){

    }
}
```

***
## .database()
You can specify your Database connection details here. Example usage:
```java
.database(new Database("jdbc:mysql://myserver.com:3306/databasename", "Username","Password", "Table_name"))
```

***
## .commands()
Specify all of the commands you want to handle here:
```java
.commands(
   new TestCommand1(),
   new TestCommand2()
);
```

***
## Specify your own JDA EventListeners

If you need to access JDA EventListeners directly (using reactions for example) you can just build JDA-CMDH and override those Methods before passing it to JDA:

```java
        CommandListener cmdListener = new CommandListener(cmdBuilder){
                @Override
                public void onMessageReactionAdd(@Nonnull MessageReactionAddEvent event) {
                    super.onMessageReactionAdd(event);
                    System.out.println(event.getReactionEmote().getName());
                }
            };
         // instantiating JDA
         ShardManager mg = new DefaultShardManagerBuilder()
                    .setToken("Discord Bottoken")
                    .addEventListeners(cmdListener)
                    .build();
```