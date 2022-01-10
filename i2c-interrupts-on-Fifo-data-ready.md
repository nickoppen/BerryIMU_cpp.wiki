
The LSMD09 has the CTRL_REG4_XM register that allows you to set a bit to generate an interrupt (INT2_XM) when the accelerometer FIFO buffer is full.

Setting it is easy. What I'm having trouble with is whether or not i2c interrupts can be set to interrupt my code running on the pi. From a quick google search it seems that they can't.

Does anyone have a working example of a program handling an i2c interrupt? 