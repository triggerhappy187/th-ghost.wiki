Information
==========

One of the main features of W3HMC is the ability to execute HTTP requests and return the response back to the map. The WebRequest library provides the API to easily do this from JASS.

Integration
==========

Copy the WebRequest library to your map and save it. The library documentation is included with the script. 

The most basic example usage can be seen below.

```
// When any player presses the escape key, a web request will be made and the response will be displayed.

scope WebReqExample initializer Init
   
    private function OnReady takes nothing returns boolean
        local WebRequest req = GetTriggerWebRequest()

        call BJDebugMsg(GetTriggerWebResponse())

        call req.destroy()
        
        return false
    endfunction

    private function StartRequest takes nothing returns nothing
       call HttpGet("https://www.hiveworkshop.com/attachments/file-txt.293355/", Filter(function OnReady))
    endfunction

    //===========================================================================
    private function Init takes nothing returns nothing
       local trigger t = CreateTrigger()
       local integer i = 0
       loop

            call TriggerRegisterPlayerEvent(t, Player(i), EVENT_PLAYER_END_CINEMATIC)
            
            set i = i + 1
            exitwhen i == bj_MAX_PLAYER_SLOTS
        endloop
        
       call TriggerAddAction(t, function StartRequest)
    endfunction

endscope
```