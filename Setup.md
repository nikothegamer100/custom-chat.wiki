# Setup Guide
This guide will show you how to set up the custom chat module. Simply follow along!

i could have done this better, but for now it's left as it is

## Step 1 - Setting up loading code
Make a Script in ServerScriptService.

![yxqAzFyHG9](https://user-images.githubusercontent.com/95834462/172836911-ee70d21b-0214-4435-8c99-e3668ada7eac.gif)

Then insert this code:
```lua
local data = {
	moderators = {},
	message_deletion = false,
        colors = {messageInput = {text = Color3.new(1,0,0)}, background = { Color3.new(0,1,1)}}, messages = {background: Color3.new(0,0,0)}
--"colors" setting is optional.
}

require(9856571623)(data)
```

Now it should be running like normal. You can name the script to anything you want, but it's best to keep it named "NikoCustomChatLoader". (optional!)

If something errors from the module, indicated by the "Failure while loading the chat.", it's mostly likely you have done something wrong.

## Step 2 - Changing Parts of the Config (data table)
If you want to add the list of moderators, you can do by doing something like this before the require part:
```lua
table.insert(data.moderators,"Voxelstice")
```
Replace "Voxelstice" with the player's username you want to be a moderator.

Your code should be looking something like this now:
```lua
local data = {
	moderators = {},
	message_deletion = false,
        colors = {messageInput = {text = Color3.new(1,0,0)}, background = { Color3.new(0,1,1)}}, messages = {background: Color3.new(0,0,0)},
--"colors" setting is optional.
}

table.insert(data.moderators,"Voxelstice")

require(9856571623)(data)
```

If you want to toggle message deletion, you can change the bool of message_deletion to `true`.

# Alternative method of doing the thing
This method is optional and is only recommended to be used by experienced users. This method also won't have the most recent updates as you have to manually update it.

## Step 1 - Getting the module
Get the module. (https://www.roblox.com/library/9856571623/custom-chat)
![Pkt6BYAYQr](https://user-images.githubusercontent.com/95834462/172836461-cf564142-7bcb-4e78-bc0e-93cadd767b2f.png)

Go to studio then insert the module.

## Step 2 - Setting up loading code
Create a Script in ServerScriptService and then put the MainModule to inside of the Script you just created.

It should then look something like this:

![RobloxStudioBeta_REv7lnHQPF](https://user-images.githubusercontent.com/95834462/172839348-8b56853a-2b71-4627-b0fa-f23c76ba764c.png)

(naming the script is of course optional.)

Then insert this code to the script you just created:
```lua
local data = {
	moderators = {},
	message_deletion = false,
        colors = {messageInput = {text = Color3.new(1,0,0)}, background = { Color3.new(0,1,1)}}, messages = {background: Color3.new(0,0,0)},
--"colors" setting is optional.
        
}

require(script.MainModule)(data)
```

Now it should work just fine.

Making changes to the config (data table) is exactly the same way as you do in the intended guide in step 2.

