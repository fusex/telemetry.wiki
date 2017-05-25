# Welcome to the telemetry wiki!

## dependencies:

1. arduino 1.5 or above
2. picoterm
3. Gnu Make

## Get Sources:

`host$ git clone --recursive https://github.com/fusex/telemetry/`

## Build and upload Rocket firmware:

`host$ cd telemetry/rocket`

`host$ make`

`host$ make upload`

open the serial monitor:

`host$ make serial`

## Build and upload Base firmware:

`host$ cd telemetry/base`

`host$ make`

`host$ make upload`

`host$ make serial`