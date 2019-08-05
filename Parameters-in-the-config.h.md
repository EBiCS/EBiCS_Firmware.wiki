#define DISPLAY_TYPE_KINGMETER_618U (1<<4)                  // King-Meter 618U protocol (J-LCD)

#define DISPLAY_TYPE_KINGMETER_901U (1<<8)                  // King-Meter 901U protocol (KM5s)

#define DISPLAY_TYPE_KINGMETER      (DISPLAY_TYPE_KINGMETER_618U|DISPLAY_TYPE_KINGMETER_901U)

**#define DISPLAY_TYPE DISPLAY_TYPE_KINGMETER_901U**

Type copy the right display type here.

**#define wheel_circumference 2.202** 	        //wheel circumference in m

**#define THROTTE_OFFSET 1210**		        //ADC-value at closed throttle 

**#define TS_COEF 2000**	                //coefficient for torque-sensor-mode

**#define TS_MODE**				//Torquesensor-Mode

**#define PAS_TIMEOUT 12000**			//time tics @ 16kHz untils motor stops

**#define RAMP_END 4000**			//time tics @ 16kHz where motor reaches full level power

**#define PH_CURRENT_MAX 300**			//iq value (phase current in rotating frame), not calibrated yet

**#define P_FACTOR_I_Q 1L**				//proportional factor for PI control of iq

**#define I_FACTOR_I_Q 0.1F**			//integral factor for PI control of iq

**#define P_FACTOR_I_D 1L**				//proportional factor for PI control of id

**#define I_FACTOR_I_D 1L**				//integral factor for PI control of id


**#define SPEC_ANGLE  -357913941L**	//motor specific angle, refer to chapter 8.3.3 maped to 2^31

**#define OFFSET_A 1025** 				//Offset of current sensing phase A

**#define OFFSET_B 1022**				//Offset of current sensing phase B

**#define OFFSET_C 1042**				//Offset of current sensing phase C

**#define CAL_V 7LL**			                // 1V / 40 digits ADC, *1/Sqrt(3) /2048 max DutyCycle

**#define CAL_I 5LL**					// 1A / 20 digits ADC

//Constants for Motor model of observer 

**#define INDUCTANCE	12LL**                            //  *10^4 0.0012			//H = V*s/A

**#define RESISTANCE 3500LL **                            // *10^4  0.35			//Ohm = V/A

**#define _T 2048**                                       // value of in Timer1 configuration

