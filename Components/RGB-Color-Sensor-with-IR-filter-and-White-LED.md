## Overview

TODO

## Links

| Description | Link |
| --- | --- |
| Adafruit | https://www.adafruit.com/products/1334 |
| Datasheet | https://cdn-shop.adafruit.com/datasheets/TCS34725.pdf |

## Python Example

```python
import smbus
import time

I2C_BUS = 1
I2C_ADD_RGB = 0x29
I2C_REG_ENABLE = 0x00
I2C_REG_ATIME = 0x01
I2C_REG_WTIME = 0x03
I2C_REG_CONFIG = 0x0D
I2C_REG_CONTROL = 0x0F
I2C_REG_ID = 0x12
I2C_REG_CDATAL = 0x14

# Connect to I2C bus
i2c = smbus.SMBus(I2C_BUS)

# Not sure why, but it seems that register addresses need to be OR'd with 0x80
device_id = i2c.read_byte_data(I2C_ADDRESS_RGB, 0x80|I2C_REG_ID)
if device_id == 0x44:
    print "RGB Color Sensor Found!"
else:
    print "Unknown version of RBG Color Sensor!"
    exit()

# Power on
i2c.write_byte_data(I2C_ADDRESS_RGB, 0x80|I2C_REG_ENABLE, 0x01)
time.sleep(0.1)

# Integration time = 2.4ms
i2c.write_byte_data(I2C_ADDRESS_RGB, 0x80|I2C_REG_ATIME, 0xFF)
time.sleep(0.1)

# Wait time = 2.4ms (WAIT should be disabled anyway...)
i2c.write_byte_data(I2C_ADDRESS_RGB, 0x80|I2C_REG_WTIME, 0xFF)
time.sleep(0.1)

# Wait long = False (WAIT should be disabled anyway...)
i2c.write_byte_data(I2C_ADDRESS_RGB, 0x80|I2C_REG_CONFIG, 0x00)
time.sleep(0.1)

# Gain = 1x
i2c.write_byte_data(I2C_ADDRESS_RGB, 0x80|I2C_REG_CONTROL, 0x00)
time.sleep(0.1)

# Enable RGBC
i2c.write_byte_data(I2C_ADDRESS_RGB, 0x80|I2C_REG_ENABLE, 0x03)
time.sleep(0.1)

# TODO is there a better way to do this block read???
i2c.write_byte(I2C_ADDRESS_RGB, 0x80|I2C_REG_CDATAL)
while True:
    data = bus.read_i2c_block_data(I2C_ADDRESS_RGB, 0)
    clear = data[1] << 8 | data[0]
    red = data[3] << 8 | data[2]
    green = data[5] << 8 | data[4]
    blue = data[7] << 8 | data[6]
    message = "C: %s, R: %s, G: %s, B: %s\n" % (clear, red, green, blue)
    print message
```
