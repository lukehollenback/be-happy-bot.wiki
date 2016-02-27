Modules allow you to extend the functionality of BeHappyBot. They are the mechanism through which you can turn BeHappyBot into whatever you want it to be.

# Using Modules #
Modules are simple Python files that are put in the `/modules` subdirectory of the directory that BeHappyBot is installed in. Many modules are included in this repository, but they may be found elsewhere as well.

In order to load a module, send BeHappyBot a private or channel message with the `!loadmod module_name`. Inversely, to unload a module, send BeHappyBot a message with the `!unloadmod module_name` command.

# Creating Modules #

Below is an example of a module that will respond to any `!cheese` commands it receives with "Where!!!". 

```
import bot


## Initialize the module when it is loaded
def init(robot):
    print "> [INFO] Let's get creamy!"


## This is called every time a bot command is found in a channel or private message
def bot_command(robot, cmd, nick, host, client, args):
    if cmd == "cheese":
        if client == robot.connection["nickname"]:
            robot.send("PRIVMSG", [nick, ":Where!!!!"])
        else:
            robot.send("PRIVMSG", [client, ":Where!!!!"])


## This is called for every single IRC command that is parsed
def irc_command(robot, cmd, fromNick, fromHost, arguments):
    print "> [INFO] I don't know how to cream that"


## De-initialize the module
def uninit(robot):
    print "> [INFO] I guess we won't get creamy anymore"
```