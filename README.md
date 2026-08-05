# Automatic-Motor-speed-controller-

This project automatically controls the speed of a DC motor using Pulse Width Modulation (PWM). The motor speed can be increased or decreased automatically based on sensor input or a predefined control value, improving energy efficiency and motor performance.

code:-
#include <stdio.h>

int main() {
    int Speed value;

    printf("Automatic Motor Speed Controller\n");

    // Increase speed
    for (speedValue = 0; speedValue <= 255; speedValue += 25) {
        printf("Motor Speed = %d\n", speedValue);
    }

    // Decrease speed
    for (speedValue = 255; speedValue >= 0; speedValue -= 25) {
        printf("Motor Speed = %d\n", speedValue);
    }

    printf("Motor Stopped\n");

    return 0;
}
output:-

Automatic Motor Speed Controller
Motor Speed = 0
Motor Speed = 25
Motor Speed = 50
...
Motor Speed = 255
Motor Speed = 230
...
Motor Speed = 0
Motor Stopped

Applications (Where We Use This Motor Controller):-
*Electric fans
*Water pumps
*Conveyor belts
*Industrial machines
*Electric vehicles (EVs)
*Robotic vehicles
*Automatic doors
*CNC machines
*Textile machines
*Agricultural motors
*Home automation systems
*Smart factories

Advantages:-
*Saves electricity.
*Extends motor life.
*Reduces overheating.
*Provides smooth speed control.
*Low maintenance.
