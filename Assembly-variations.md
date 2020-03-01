# Where to lodge / mount / assemble it?

While the primary project aim was to integrate the SDR seamlessly inside the radio, there are some other assembly variations that might suit better your milleage. In order of simplicity, those are the options:

## 1. Panadapter on the radio, SDR in the outside
![FT-991/A with external FI port]()

*FT-991/A with external FI port*

This is by far the simplest and least intrusive design. Actually, this was my first implementation to assure that everything was indeed working. All it takes is unplugging a U.FL. connector and tapping 13.8V from the radio.

**Pros:**
* Very simple and minimum modification and effort required.
* Works nicely as a proof of concept and for wetting your toes in the project.

**Cons:**
* Extra cable coming out of the radio
* Ground loop
* Risk introducing external signal in your radio receive chain
* The cable might radiate RF inside the radio (*)
* Needs choking in the FI cable (*)

(*) - These can be mitigated if you attach an [SMA flange connector](https://www.google.com/search?client=firefox-b-d&q=sma+connector+flange) to your radio chassis 

## 2. Panadapter and SDR in the radio, external USB connection
![FT-991/A with internal SDR, external USB cable]()

In this scenario, the panadapter and the SDR are lodged inside the radio. The FI signal is contained inside the radio and not subjected to introducing noise to your radio RX block

**Pros:**

**Cons:**

## 3. Panadapter and SDR in the radio, internal USB connection
![FT-991/A, internal panadapter and SDR, no external wires]()

