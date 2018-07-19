## Usage Guide
### Adding Admins
To add admins, add them into the table in the configuration at the top of script:
```lua
local admins = {
  ["Raymonf"] = 1,
  [178] = 1,
}
```
Both user IDs and player names are supported.
#### Power Levels
Power levels determine the commands the user is allowed to use. You can declare power levels by changing the number after the equal sign of their entry in the admins list.<br><br>
Power Levels:
* 1: Server Owner
* 2: Administrator
* 3: Temporary Administrator
* 4: Moderator
* 5 and Above: Regular User
<br><br>
Command power levels can be changed using the `modifycommand <command> <level>` command.
### Adding Banned Users
To add banned users, add them into the table in the configuration near the admin table
```lua
local banned = {
  "dap300",
  "billy",
}
```
Like with admins, both user IDs and player names are supported.
Make sure to keep the curly brackets! Commas and block quotes are also necessary.
### Adding / Removing Prefixes
The prefix table is at the top of the script and it looks like this:
```lua
local prefixes = { -- Admin prefixes, e.g "<prefix>kill Carrot"
  ":",
  ";",
  "@",
  ".",
  ">",
  "/",
  "$",
  "!",
}
```
You can add prefixes the same way you'd add banned users or admins.
### Adding Commands
Advanced users may want to extend CNT's functionality by adding commands.<br><br>
To add commands, scroll down to the point in the script which says this:
```lua
local commands = {}
```
Commands are written like this:
```lua
-- Kills a player.
commands.kill = {}
commands.kill["command"] = function(sender, arguments, targets) -- sender is a Player object, arguments is a string table and targets is a Player table
  if NoArguments(arguments) then
    return
  end
  for _, player in pairs(targets) do -- for every player in targets do
    if player.Character and player.Character.Humanoid.Health > 0 then -- if players character exists and player is alive
      player.Character:BreakJoints() -- kill player
    end
  end
end
commands.kill["level"] = 4 -- level the command is at
commands.kill["description"] = "Kills a player by breaking their joints." -- description of the command
commands.murder = commands.kill -- alias for the command (not necessary)
```
The above command, when executed using `<prefix>kill <player>` will kill the player you choose. <br><br>
Functions are also fully documented in the code for anyone who would like to add more than just commands.