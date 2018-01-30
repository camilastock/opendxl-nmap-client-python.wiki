The OpenDXL Nmap Client provides a high level wrapper for invoking the Nmap tool via Data Exchange Layer (DXL) fabric.

The purpose of this library is to allow users to invoke Nmap commands (choosing the corresponding nmap's arguments) without having to focus on lower-level details such as Nmap-specific DXL topics and message formats.

This client requires the _OpenDXL Nmap Service_ to be running and available on the DXL fabric.

A Python-based implementation of an OpenDXL Nmap service is available here:

[OpenDXL Nmap Python Service](https://github.com/camilastock/opendxl-nmap-service-python)