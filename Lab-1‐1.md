### Overview:
We familiarized ourselves with the cisco catalyst 3750g series switch.
We used the official cisco documentation for the catalyst 3750g series switch.
https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html 

### To reset passwords:

- Downloaded putty from the official putty website (64 bit putty.exe under alternative binaries)
Plugged in switch, plugged in serial console cable (light blue) into USB port on Workstation. Plugged cable into port on back of switch marked console.
- Opened Putty:
- Under Connection - Go to Serial and enter the following:
- Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none

~~~
flash_init
en
Configure terminal
enable secret <badpassword>
line console 0 
password 
<badpassword>
login 
exit
service password-encryption
end 	to exit config mode
write memory
show running-config
~~~