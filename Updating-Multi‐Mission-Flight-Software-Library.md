# Updating Multi-Mission Flight Software Library

## Version Control

Unlike much of the other Terrapin Rocket Team repositories, this repository follows strict version control standards. In order to make any changes to this repository, you must create a new branch, make your changes and then open a pull request. Every pull request must be looked over and approved by an individual familiar with the code base.

## Add Specific Sensor

### Setup
This process should be followed when you want to add a sensor who's type has already been added but one that specific chip hasn't had code added for. Before going into this process check to make sure that this sensor hasn't already been added by going to /Sensors/{Sensor Type}/{Sensor Type}.h and looking at the comment that starts "Code Written for [...]"
1. Start out by creating a .h and .cpp for your sensor
* Located in /Sensors/{Sensor Type}/
* Titled {Sensor Name}.h and {Sensor Name}.cpp

The header and implementation file that you create should be unit tested using the sensor before adding to this library and should be able to operate independent of this library.

### Creating {Sensor Name}.h
    #ifndef {Sensor Name}_H
    #define {Sensor Name}_H

    #include <{Any needed external libraries}>

    bool setup{Sensor Name}();
    double get{Sensor Name}{Data 1}();
    double get{Sensor Name}{Data 2}();
    ...

    #endif

### Creating {Sensor Name}.cpp
Write the necessary implementation files for the header file above. This will be very dependent on the sensor you are using.

### Updating {Sensor Type}.h
1. Add "#include {Sensor Name}.h
1. Add "{Sensor Name}" to comment with list of supported sensors

### Updating {Sensor Type}.cpp
1. To setup{Sensor Type}() add elif block that checks sensor name, runs the setup and sets the appropriate data flags
1. To read{Sensor Type}() add elif block that checks sensor name, runs get{Sensor Name}{Data 1}(), get{Sensor Name}{Data 2}() functions

## Add Sensor Type

### Setup
This process should be followed when you want to add a new type of sensor.
1. Create the following folders and files
* Create /Sensors/{Sensor Type}
* Create /Sensors/{Sensor Type}/{Sensor Type}.h
* Create /Sensors/{Sensor Type}/{Sensor Type}.cpp

### Creating {Sensor Type}.h
    #ifndef {Sensor Type}_H
    #define {Sensor Type}_H

    #include <string>

    // #include specific sensor header files
    class {Sensor Type} {
        //Code written for ['Specific Sensor Name 1', 'Specific Sensor Name 2', ...]
    public:
        std::string sensorName;
        bool setupSuccessful;
        data1
        data2
        ...

        {Sensor Type}();
        {Sensor Type}(std::string inputSensorName);
        void setup{Sensor Type}();
        void read{Sensor Type}();

        void setcsvHeader();
        String getcsvHeader();
        void setdataString();
        String getdataString();

    private:
        bool {data 1}Flag;
        bool {data 2}Flag;
        ...

        String csvHeader;
        String dataString;

    };

    #endif

### Creating {Sensor Type}.cpp
    #include "{Sensor Type}.h"

    {Sensor Type}::{Sensor Type}(std::string inputSensorName){
        sensorName = inputSensorName;
        setupSuccessful = false;
        {data 1}Flag = false; {data 2}Flag = false; ...;
    }

    void {Sensor Type}::setup{Sensor Type}(){
         if(sensorName == "{Specific Sensor 1}"){
              // Specific sensor 1 setup
         }
     }

    void {Sensor Type}::read{Sensor Type}(){
        if(!setupSuccessful){
            return;
        }
        if(sensorName == "{Specific Sensor 1}"){
            // Get specific sensor 1 data
        }
    }

    void {Sensor Type}::setcsvHeader(){
        csvHeader = "";
        if({Data 1}Flag){
            csvHeader += "{Sensor Abbreviation} "; csvHeader += "{Data 1}"; csvHeader += ",";
        }
        ...
    }

    String {Sensor Type}::getcsvHeader(){
        return csvHeader;
    }

    void {Sensor Type}::setdataString(){
        dataString = "";
        if({data 1}Flag){
            dataString += String({data 1}); dataString += ",";
        }
        ...
    }

    String {Sensor Type}::getdataString(){
        return dataString;
    }

### Updating /State/State.h
Add the following lines to the appropriate places
* #include "../Sensors/{Sensor Type}/{Sensor Type}.h"
* {Sensor Type} state{Sensor Type};
* void add{Sensor Type}(const {Sensor Type}& {Sensor Type});
* bool {Sensor Type}Flag;

### Updating /State/State.cpp
1. Create the implementation of the following functions
* void add{Sensor Type}(const {Sensor Type}& {Sensor Type});
2. Update the following functions
* State::State(): Add {Sensor Type}Flag set to False
* void State::setcsvHeader(): Add these lines
>     if({Sensor Type}Flag){
>         csvHeader += state{Sensor Type}.getcsvHeader();
>     }
* void State::setdataString(): Add these lines
>     if({Sensor Type}Flag){
>        dataString += state{Sensor Type}.getdataString();
>     }