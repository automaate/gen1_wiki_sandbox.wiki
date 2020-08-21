# ![Microchip Technology](images/mhgs.png) Add a Widget Event

It’s time to add an event. You’ll start by working on the user interface created from Add a New Screen tutorial.

Events adds behavior to your application. In this tutorial, we will add a handler to respond to a release event on the **qsButton**. The handler will transition the application from screen0 to screen1.

When you have completed the steps...

## Add a Release Event

Enable the release event

1. In the Screen designer or Screen Tree pane, select **qsButton** to activate its properties in the Object Editor.

![Microchip Technology](images/lcug_quickstart_eventqsbutton.png)

In the Object editor under Events section, enable **Released**. Alternatively, you can click **Project->Event Manager** to display the Event Manager. 

![Microchip Technology](images/lcug_quickstart_eventmanagerqsbuttton.png)

Upon MHC generate, the following event callback code will be generated:

**le_gen_screen_Screen0.h**

    // event handlers
    // !!THESE MUST BE IMPLEMENTED IN THE APPLICATION CODE!!
    void event_Screen0_qsButton_OnReleased(leButtonWidget* btn);

**le_gen_screen_Screen0.c**

    Screen0_qsButton->fn->setReleasedEventCallback(Screen0_qsButton, event_Screen0_qsButton_OnReleased); |

**app_Screen0.c** - We recommend users create a separate applicaton file for each screen. Event handlers defined in le_gen_screen_Screen0.h should be implemented in your app_Screen0.c file. Implemented the following code in your app_Screen0.c file.

    // event handlers
    void event_Screen0_qsButton_OnReleased(leButtonWidget* btn)
    {
        legato_showScreen(screenID_Screen1);                    // transition to screen1
    }


Click **File > Save** to finalize your new event addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In Add new Event tutorial, you learned how to use the Event Manager window to enable composer to generate qsButton released event code. You learn to create individual application files for each screen defined in your design. You also learn that your application needs to implement the callback code to handle the released event. At this point, you’re ready for that last tutorial in this series -- add a new Screen Event.
Go to the next tutorial in this series: [How to add a Screen Event](./UserGuide-LGC_AddScreenEvent).


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)