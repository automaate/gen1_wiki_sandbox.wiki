# ![Microchip Technology](images/mhgs.png) Create New Event

Events and business logic contain in your application code add behavior to your application.

The widgets that are capable of responding to events are Input Widgets. Display widgets are view only.

## Add a Release Event

1. Add a Input Widget to you design. For example, add a Radio Button Widget.

In the Object editor under Events section, enable **Checked**. Alternatively, you can click **Project->Event Manager** to display the Event Manager to enable **Checked**

![Microchip Technology](images/lcug_newproject_eventchecked.png)

Upon MHC generate, the following event callback code will be generated:

**le_gen_screen_Screen0.h**

    // event handlers
    // !!THESE MUST BE IMPLEMENTED IN THE APPLICATION CODE!!
    void event_Screen0_CheckBoxWidget0_OnChecked(leCheckBoxWidget* btn);

**le_gen_screen_Screen0.c**

    Screen1_CheckBoxWidget0->fn->setCheckedEventCallback(Screen1_CheckBoxWidget0, event_Screen0_CheckBoxWidget0_OnChecked);

**app_Screen0.c** - We recommend users create a separate applicaton file for each screen. Event handlers defined in le_gen_screen_Screen0.h should be implemented in your app_Screen0.c file. Implemented the following code in your app_Screen0.c file.

    // event handlers
    void event_Screen0_CheckBoxWidget0_OnChecked(leCheckBoxWidget* btn)
    {
         // add business logic
    }


Click **File->Save** to finalize your new event addition.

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