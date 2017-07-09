In this wiki, I will try my best to explain how to setup a menu.

The first step to making a menu, you must always have a title and update function in order for it to work. To do this do something like this.

    TriggerEvent("GUI:Title", "Example Menu")

    -- Menu Options will go here.

    TriggerEvent("GUI:Update")

This will then add a title of "Example Menu", along with getting the menu ready for options.

### Different Options, How to add them, and how to handle them.

   Plain Option:

    TriggerEvent("GUI:Option", "Example Option", function(cb)
        if (cb) then
            -- Do stuff here
        end
     end)

   Bool (Toggle) Option:

   For this option, somewhere you have to define a variable for it to keep your toggle.

    local exampleToggle = false -- Do not put this part in a loop.

    TriggerEvent("GUI:Bool", "Example Bool", exampleToggle, function(cb)
        exampleToggle = cb
    end)

   Int (Number) Option:
  
   For this option, you again will need to define a variable for it to keep your number state.

    local exampleNumber = 0 -- Do not put this part in a loop

    TriggerEvent("GUI:Int", "Example Int", exampleNumber , 0, 55, function(cb)
        exampleNumber = cb
    end)

   String Switching Option:

    local exampleArray = {"TEST","TEST2","TEST3"}
    local exampleArrayPosition = 1 -- Do not add either of these to a loop.

    TriggerEvent("GUI:StringArray", "string:", exampleArray, exampleArrayPosition, function(cb)
        exampleArrayPosition = cb
    end)

## NONE OF THIS WILL DISPLAY IF YOU ARE NOT RUNNING THE TRIGGERS.