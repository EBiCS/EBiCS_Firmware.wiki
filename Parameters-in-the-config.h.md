lines, that are not described here don't have to be adjusted

**#define DISPLAY_TYPE DISPLAY_TYPE_KINGMETER_901U** //copy the right display type here.

**#define wheel_circumference 2.202** 	        //wheel circumference in m

**#define THROTTE_OFFSET 1210**		        //ADC-value at closed throttle 

**#define TS_COEF 2000**	                //coefficient for torque-sensor-mode

**#define TS_MODE**				//Torquesensor-Mode, comment out this line, if you want to use current levels.

**#define PAS_TIMEOUT 12000**			//time tics @ 16kHz untils motor stops

**#define RAMP_END 4000**			//time tics @ 16kHz where motor reaches full level power

**#define PH_CURRENT_MAX 300**			//iq value (phase current in rotating frame), not calibrated yet

**#define P_FACTOR_I_Q 1L**				//proportional factor for PI control of iq

**#define I_FACTOR_I_Q 0.1F**			//integral factor for PI control of iq

**#define P_FACTOR_I_D 1L**				//proportional factor for PI control of id

**#define I_FACTOR_I_D 1L**				//integral factor for PI control of id


**#define SPEC_ANGLE  -357913941L**	//motor specific angle, refer to chapter 8.3.3 maped to 2^31

**#define CAL_V 7LL**			                // 1V / 40 digits ADC, *1/Sqrt(3) /2048 max DutyCycle

**#define CAL_I 5LL**					// 1A / 20 digits ADC

//Constants for Motor model of observer 

**#define INDUCTANCE	12LL**                            //  *10^4 0.0012			//H = V*s/A

**#define RESISTANCE 3500LL**                            // *10^4  0.35			//Ohm = V/A


To run the motor, you have to adjust some paramters first:
phase current offsets: 
1. flash the firmware, but don't connect the motor yet.
2. connect a USB-to UART converter (or a bluetooth module) to the display connector, see the [tutorial for the Kunteng](https://github.com/stancecoke/BMSBattery_S_controllers_firmware/wiki/07---The-Diagnostics-Mode), it's the same there. 
3. Set the display type to DEBUG.
4. power the controller just by the STLink, look at the data that is sent from the controller. (e.g. with HTerm for windows or Blueterm on android, if you use a BT-module.
The sent parameters are (at the moment Aug. 7th 2019):

motor current iq (processed adc values, not physical amps), duty cycle (0 ... 2048), current target iq, timing of current sampling, phase current ADC value from injected conversion, phase A current ADC value from regular conversion, phase B value, phase C value.

5. motor phase and hallsensor connection: you have to find the proper combination. I don't have a e-bike from an OEM, so I can't check the origin wiring. If the wires can't be swapped easily because of the used plugs (e.g. Higo) we will have to do the swap in the code.







