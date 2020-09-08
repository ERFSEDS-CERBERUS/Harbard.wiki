## Actors

 * Fuel Tanks
    * The fuel tanks on the rocket
 * Engine
    * The fancy liquid bi-propellant engine that is the point of this project
 * Rocket
    * Concerned with general rocket information that is not specified elsewhere
 * Tower
    * The tower for the rocket
 * Parachutes
    * The things that make the rocket not crash and break on impact with the ground
 * Launch Officer(pls fix this name I am pretty sure its wrong)
    * The person who will be controlling the rocket and giving a go for launch
 * Ground Station
    * The computer that the avionics will talk to

## Use Cases

 * Monitor tanks
    * Monitor the pressure, temperature, and level of the tanks to ensure everything is nominal
 * Abort
    * Unsafe Conditions Abort
        * Launch conditions are not optimal, cancel the planned launch
    * Over angle abort
        * Rocket is angled over too much, hard abort
    * Pressure Temperature Abort
        * Fuel, pressure, temperature values are out of line, hard abort 
 * Deploy Parachutes
    * Drogue
        * Fire drogue chute
    * Main
        * fire main chute
 * Request Data
    * Request Fuel levels
    * Request Fuel temperatures
    * Request Fuel pressures
    * Request Sensor Data
 * Launch
 * Open Valves

## Use Case Diagram
