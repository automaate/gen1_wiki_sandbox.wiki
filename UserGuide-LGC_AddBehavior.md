# ![Microchip Technology](images/mhgs.png) Add a Behavior

It’s time to behavior. You’ll start by working on the user interface created from Add Interface tutorial.

Events adds behavior to your application. In this tutorial, we will add a widget and screen event. The Widget event will capture a released event on the **qsButton** to transition the display to the screen1 interface. Screen0 will capture a screen event. And then finally, the cancel button will capture a released event to transition the UI back to screen0.

## Add a Release Event for qsButton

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

## Add a On Show Event for screen1

Enable the On Show event

1. In the Screen designer select **screen1** to activate its properties in the Object Editor.

![Microchip Technology](images/lcug_quickstart_eventqsbutton.png)

In the Object editor under Events section, enable **On Show**.

![Microchip Technology](images/lcug_quickstart_eventmanagerqsbuttton.png)

Upon MHC generate, the following event callback code will be generated:

**le_gen_screen_Screen1.h**

    // Screen Events:
    void Screen1_OnShow(); // called when this screen is shown);

**le_gen_screen_Screen1.c**

    Screen1_OnShow(); // raise event |

**app_Screen1.c** - We recommend users create a separate applicaton file for each screen. Event handlers defined in le_gen_screen_Screen1.h should be implemented in your app_Screen1.c file. Implement the following code in your app_Screen1.c file.

    // event handlers
    void Screen1_OnShow()
    {
    Screen0_SplashHarmonyLogo->fn->setVisible(Screen0_SplashHarmonyLogo, LE_TRUE);
    Screen0_SplashHarmonyLogo->fn->setAlphaEnabled(Screen0_SplashHarmonyLogo, LE_FALSE);
    }

Click **File > Save** to finalize your new event addition.


## Add a Release Event for Cancel Button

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

In this tutorial, you learned how to use the Event Manager window to enable composer to generate qsButton and cancel button released event code. You learn to enable an onShow event for screen1. These events allow you to control your applications behavior. At this point, you’re ready build an run your application. This tutorial series is complete.


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)