# Qapass LCD 1602 I2C

The I2C protocol requires pull up resistance of approximately 4.7 kOhm for a peripheral to be detected by the MCU. However, despite previous projects utilizing the LCD with little to no issue, the LCD and board we have access to lack the pull up resistance necessary to be functional. As a result, the pull up resistances were added using a breadboard and 4 resistors with resistances of 2.4 kOhm obtained from the workshop.

This issue took approximately 5 days of work to resolve.