# Audi A4 B9 tailgate lift motor control using pulse timing as a speed calculation method [STM32L432KC]
The part number is [8W9827851A](https://allegro.pl/listing?string=8W9827851A). We are going to experiment with a speed control loop. The goal is to get familiar with limitations of pulse timing as a speed calculation method. A low-CPR (counts per revolution) sensor is used to explore limits of the closed-loop dynamics. Filtering is king, but measuring is queen - and the queen is always right. That is why we usually go for pulse timing when it comes to speed calculation. The tailgate lift motor is equipped with two three-wire Hall effect sensors - a full quadrature incremental encoder interface is then at our disposal. The first chapter of the speed calculation trilogy is told [here](https://github.com/ufnalski/bmw_steering_column_adjust_motor_l432kc).

![Audi A4 tailgate lift motor in action](/Assets/Images/audi_a4_tailgate_lift_motor_in_action.jpg)
![Speed control via pulse timing (serial plotter)](/Assets/Images/audi_a4_tailgate_lift_motor_pulse_timing.JPG)
![Audi A4 tailgate lift motor quadrature encoder (Hall sensors TOP)](/Assets/Images/audi_a4_tailgate_lift_motor_encoder_top.jpg)
![Audi A4 tailgate lift motor quadrature encoder (Hall sensors BOTTOM)](/Assets/Images/audi_a4_tailgate_lift_motor_encoder_bottom.jpg)
![Audi A4 tailgate lift motor quadrature encoder (magnetic ring)](/Assets/Images/audi_a4_tailgate_lift_motor_magnetic_ring.jpg)

# Missing files?
Don't worry :slightly_smiling_face: Just log in to MyST and hit Alt-K to generate /Drivers/CMCIS/ and /Drivers/STM32L4xx_HAL_Driver/ based on the .ioc file. After a couple of seconds your project will be ready for building.

# Readings
* [Audi A7 C7 (4G) power liftgate actuator](https://github.com/ufnalski/audi_a7_stabilus_powerise_l432kc)
* [Chopper-Stabilized Precision Hall-Effect Latches](https://www.allegromicro.com/en/products/sense/switches-and-latches/latches/a1220-1-2-3) (Allegro MicroSystems)
* [A1220, A1221, A1222, and A1223](https://www.allegromicro.com/-/media/files/datasheets/a1220-1-2-3-datasheet.pdf) (Allegro MicroSystems)
* [Incremental/quadrature encoder pulse timing for speed calculation](https://github.com/ufnalski/incremental_encoder_pulse_timing_l432kc)
* [web-serial-plotter](https://github.com/sekigon-gonnoc/web-serial-plotter) (sekigon-gonnoc)

# Call to action
Create your own [home laboratory/workshop/garage](http://ufnalski.edu.pl/control_engineering_for_hobbyists/2025_dzien_popularyzacji_matematyki/Dzien_Popularyzacji_Matematyki_2025.pdf)! Get inspired by [ControllersTech](https://www.youtube.com/@ControllersTech), [DroneBot Workshop](https://www.youtube.com/@Dronebotworkshop), [Andreas Spiess](https://www.youtube.com/@AndreasSpiess), [GreatScott!](https://www.youtube.com/@greatscottlab), [bitluni's lab](https://www.youtube.com/@bitluni), [ElectroBOOM](https://www.youtube.com/@ElectroBOOM), [Phil's Lab](https://www.youtube.com/@PhilsLab), [atomic14](https://www.youtube.com/@atomic14), [That Project](https://www.youtube.com/@ThatProject), [Paul McWhorter](https://www.youtube.com/@paulmcwhorter), [Max Imagination](https://www.youtube.com/@MaxImagination), [Nikodem Bartnik](https://www.youtube.com/@nikodembartnik), [Stuff Made Here](https://www.youtube.com/@StuffMadeHere), [Mario's Ideas](https://www.youtube.com/@marios_ideas), [Aaed Musa](https://www.aaedmusa.com/), [Haase Industries](https://www.youtube.com/@h1tec), and many other professional hobbyists sharing their awesome projects and tutorials! Shout-out/kudos to all of them! Promote [README-driven learning](http://ufnalski.edu.pl/proceedings/sene2025/Ufnalski_PE_formatted_SENE_2025.pdf) :sunglasses:

> [!WARNING]
> Feedback control systems - do try them at home :grey_exclamation:

220+ challenges to start from: [Control Engineering for Hobbyists at the Warsaw University of Technology](http://ufnalski.edu.pl/control_engineering_for_hobbyists/Control_Engineering_for_Hobbyists_list_of_challenges.pdf).

Stay tuned!
