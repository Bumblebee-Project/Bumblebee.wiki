*directly copied from https://github.com/MrMEEE/bumblebee/issues/445*

A lot of feature requests. Maybe we can separate each accepted one to an other thread.

1) P1 : Change the way we configure Bumblebee : it should be via a graphical interface, not via a terminal. Maybe we should see if some other packages have a user-requiring configuration process and see how they do it.

2) P2 : Add support for as most as possible models. I think that #436 is a part of the work to be done here. The second part is to be sure that people are using this scripts by cleaning the DB or manually fill the DB with the correct informations for each model.

3) P3 : Improve the DB. We should add system-version and give the user the ability to sort the DB by the fields of his choice. And the DB should be sorted by default by Manufacturer name and then system-product-name and finally system version.

4) P4 : A lot of work to let the user choose between nVidia proprietary driver and nouveau driver. This include doing all the work to make bumblebee able to use nouveau.

5) P4 : A quite requested feature : be able to run the whole system via bumblebee.

6) P4 : Improves the way bumblebee works : 

6.a) Implement a "switch" button : when you click on it, everything goes to the nVidia card, when you click again, everything goes back to the intel. this may use 6.b)

6.b) Make a list of apps that should be run via bumblebee if not on battery and automatically run them via  Bumblebee.

7) P4 : Find a better way than VirtualGL to use the nVidia card. Maybe by reversing the nVidia windows drivers, but it requires much more skills. The final goal is to do it "hardwarely", as it is on Windows.

8) P4 : Bumblebee for AMD solutions. AMD has now included integrated graphics to his last proc, so they will probably be a similar technology there. And also for AMD graphics with Intel or AMD procs. So at last 4 configurations :

-Intel/nVidia
-AMD/nVidia
-Intel/AMD
-AMD/AMD

9) P2 : Clean the code, "secure" it. We should clean the code to simplify it by using more system specific commands (sorts of APIs) and be the more strict possible to avoid problem like the one that increased the bumblebee viewers by 200,000... Maybe branching could be a good idea.

10) P5 : It looks like some models have a LED indicator showing which card is running (in fact, Intel if the nVidia one is off, nVidia else, as the intel one is ever running). It may be ACPI I think, maybe adding this info to the ACPI wiki if it's ACPI, and adding the commands used to do that. #435 will be the thread for that.

11) P4 : Support for video output ports : VGA, HDMI, DisplayPort ...

12) P2 : Improves enable/disable scripts. #436 will provide a powerfull tool for that, as it's looks like the calls are ever the sames. Moreover, the scripts should be aware of the card state in order to not enabling it when already enabled and idem for disabling. (Sometimes this stuck the card).

13) P1 : Not require the user to re-run bumblebee-configuration after an nvidia update.

Px is the priority of each task (we may debate each), 1>2>3>4>5...

This list is not exhaustive, and may change as ideas are added or solved, and is only suggestive, nothing is mandatory.