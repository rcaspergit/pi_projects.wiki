This section will address three memory technologies. They are:

1. [M27C256B UV Erasable PROM](https://github.com/rcaspergit/pi_projects/tree/master/Memory/M27C256B)
2. [W27E040-12 Electrically Erasable PROM requiring 14 volts for clear and 12 volts for writes](https://github.com/rcaspergit/pi_projects/tree/master/Memory/W27E040-12)
3. [EEPROM with write and clear voltages equal to Vcc chip voltage](https://github.com/rcaspergit/pi_projects/tree/master/Memory/AT28C256_EEPROM)

The first and second technologies will be managed together and documented on a activities document describing the acquisition, dumping, clearing and programming of the two PROM technologies.The steps taken have been captured in this [Doc](https://github.com/rcaspergit/pi_projects/blob/master/docs/reports/Older_Memory_Tech.docx)

The third EEPROM will be discussed separately with content related to unlocking the PROM and programming it with 6502 machine code supporting a simple computer leveraging 555 timer derived single step clock, 6502 microprocessor, and and AT28C256 EEPROM