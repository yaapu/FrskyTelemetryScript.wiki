The CRSF protocol has been added to ArduPilot starting with version 4.1.x
Like fport CRSF can carry both RC and bidirectional telemetry.
The CRSF receiver can be wired to an ArduPilot FC in 2 ways, by using RCIN or by using a serial port (SERIAL_PROTOCOL=23).
For telemetry support it requires the usage of a serial port.
CRSF native telemetry is supported by OpenTX as sensors, so users would normally have to discover and display them on widgets or telemetry pages.
This works really well but unfortunately CRSF native telemetry does not support all the telemetry data that passthrough offers.