# W25Qx Driver for STM32F407

<h3>
Driver covers all the major functions of the famous flash memory required to read and write data to the chip. The board used to design and test the driver
the Devbox's STM32F407VGT6
</h3>


<h3>
The board contains a W25Q16x serial flash memory and this is used to develop and test the driver. But this driver can be used to communicate with any member of the W25Q family. 
The pins used to connect the chip are:
<li> PA15 -> nCSS
<li> PB03 -> SPI1_CLK
<li> PB04 -> SPI1_MISO
<li> PB05 -> SPI1_MOSI
</h3>

<h3>
Compared to the regular SPI1 pins on the STM32s, these pins are remapped so the user should be aware of this. 
<br>
Jumping right into usage:
<br>
<br>
<br>
W25Qx_Typedef W25QX16;
<h4>
Declare this struct as this will be used to configure the hardware. </br>
The members of this struct are: </br>

| Member          | Data Type   | Data Flow | Acceptable Values |
|-----------------|-------------|-----------|-------------------|
| SPI_Port        | SPI_TypeDef | Input     | SPI1, SPI2, SPI3  |
| pin_remap       | bool        | Input     | true, false       |
| Manufacturer_ID | uint8_t     | Output    | val               |
| Memory_Type     | uint8_t     | Output    | val               |
| Capacity        | uint8_t     | Output    | val               |
| Unique_ID       | uint64_t    | Output    | val               |
| Last_Address    | uint64_t    | Output    | val               |

</h4>
</h3>


[W25QX_Init](https://github.com/embeddedalpha/W25Qx_Flash/wiki/W25QX_Init)

</br>

[W25Qx_Release_Power_Down]()

</br>

[W25Qx_Write_Byte]()

</br>

[W25Qx_Store_Last_Position]()

</br>

[W25Qx_Read_Last_Write_Poisition]()

</br>

[W25Qx_Chip_Erase]()

</br>

[W25Qx_Block_Erase]()

</br>

[W25Qx_Read_Byte]()

</br>

[W25Qx_Write_Page]()

</br>

[W25Qx_Read_Page]()

</br>

[W25Qx_Fast_Read_Page]()

</br>


