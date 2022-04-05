Some microprocessors have problems detecting which board half is connected to the PC based on voltage.
This can be resolved by adding SPLIT_USB_DETECT to keymaps/\<mykeymap\>/config.h. See: 
- https://github.com/qmk/qmk_firmware/blob/master/docs/feature_split_keyboard.md#hardware-configuration-options
- https://deskthority.net/wiki/Elite-C
- https://medium.com/@keebio/the-case-of-the-wayward-elite-c-73f0fd691f88