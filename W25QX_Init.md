# W25QX_Init

`void W25QX_Init(W25Qx_Typedef *self)`
<h4>
Calling this function and passing the W25Qx_Typedef created earlier initializes the SPI hardware block and returns the Manufacturer_ID, Memory_Type, Capacity, and Unique_ID of the chip for debugging. The user can print these as per requirement.
</h4>

```C
W25QX.SPI = self->SPI_Port;
W25QX.Frame = SPI_Frame_8Bit;
W25QX.type = SPI_Full_Duplex_Master;
W25QX.mode = SPI_Master;
W25QX.LSB_MSB = 0;
W25QX.frequency = 3;
W25QX.nCSS_Port = GPIOA;
W25QX.nCSS_pin = 15;
W25QX.pin_remap = self->pin_remap;
W25QX.polarity = 1;
W25QX.phase = 1;
W25QX.DMA_TX = 0;
W25QX.DMA_RX = 0;
SPI_Init(W25QX); 
```

<h4>
Inside the .c file, all the functions are implemented. The SPI mode, frequency, data format, data length, phase, polarity, DMA TX and RX are configured here. The board used here has the chip's nCSS pin connected to pin PA15. This might not be the case with a separate chip and the user should change these 2 parameters accordingly. </br>
These configurations are passed to SPI_Init() functions to configure the SPI block.
</h4>

```C
W25Qx_Release_Power_Down();
Delay_us(5);
```
<h4>
This function is explained separately in its own page so take a look here.
</h4>

```C
SPI_CSS_Low(W25QX);
SPI_TRX_Data(W25QX, 0x9F);
self -> Manufacturer_ID = SPI_TRX_Data(W25QX, 0xAA);
self -> Memory_Type = SPI_TRX_Data(W25QX, 0xAA);
self -> Capacity = SPI_TRX_Data(W25QX, 0xAA);
SPI_CSS_High(W25QX);
```
<h4>
This function is explained separately in its own page so take a look here.
</h4>


<h4>
Example Code:
</h4>

```C
W25QX16.SPI_Port = SPI1;
W25QX16.pin_remap = true;
W25QX_Init(&W25QX16);
```



