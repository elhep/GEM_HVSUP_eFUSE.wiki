This is the seven-channel power supply for triple GEM detectors.

Features:

- 7 pluggable channels with 20kV isolation DC/DC converters and ESP32 MCU
- 4 outputs per channel for large area GEM detectors
- integrated 6kV 6W supply DC/DC converter
- single 12V operation; 4-pin Molex ATX-type connector
- 10/100/1000T Ethernet control interface based on Raspberry PI
- sink/source capability of the active voltage divider (PNP+NPN AVD)
- remote control over MQTT, web and mobile app
- 8-step voltage tuning for each channel (+/- ~25V); 16-step tuning will be added in rev1.1
- HV measurement for every channel
- Global HV current and voltage measurement
- 12V input power, current and voltage measurement
- 5V internal rail power, current and voltage measurement
- remote humidity/temperature/pressure sensor (external sensor over RJ45 cable)
- current measurement for each output for each channel; 28 in total
- current limit setting for each channel (0-30uA); 28 in total
- monitoring of AVD current (sink, source)
- discharge statistics per every output per every channel (will be added in rev1.1)
- programmable discharge statistics threshold for every channel
- OTA firmware update
- embedded database and visualisation
- HV interlock input (LEMO) and HV present output (LEMO); will be added in rev1.1 
- output current self-calibration; will be added in rev1.1


![](https://private-user-images.githubusercontent.com/4325054/304122874-f12c8781-85af-4a51-8c83-df57dff54ba2.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDc3NDkyMDIsIm5iZiI6MTcwNzc0ODkwMiwicGF0aCI6Ii80MzI1MDU0LzMwNDEyMjg3NC1mMTJjODc4MS04NWFmLTRhNTEtOGM4My1kZjU3ZGZmNTRiYTIuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDIxMiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAyMTJUMTQ0MTQyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NmYwNWE2YWVlOGQzMDdhZmY5NWZjYWQxOGRkOGI3NzQxYjhiM2RkY2Q3NjA4NTc5OTkzN2E3NmRlNTg5MWM5NiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.4Ku7ZCoH1doZ_BUtc7Aw1bu6nwXVqLdWPjgIIUivrZQ)


