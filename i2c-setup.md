![diagram](https://raw.githubusercontent.com/scanner-darkly/orcas-heart/master/docs/i2c04.jpg)

in order to use orca's heart with one of the supported i2c modules (er-301 / telexo / just friends) you will need to establish i2c connection. refer to [the i2c guide](https://llllllll.co/t/a-users-guide-to-i2c/19219) for details.

please note if you're not running it on teletype you will also need an i2c backpack or a txb module (to provide power and pullup resistors for the i2c bus). for more info see https://github.com/scanner-darkly/polyearthsea/wiki/i2c-set-up

once you have i2c connected, enable it for your specific device. open the i2c page by pressing on the top right corner button. there are 4 buttons in the rightmost column which switch between:

no i2c (row 2) | er-301 (row 3) | just friends (row 4) | telexo (row 5)

as soon as you select an i2c device it will send the sequence to it. 4 voices are available for telexo (8 if you have 2 connected and configured to work with different i2c addresses), 6 voices are available for just friends and 8 voices are available for er-301 (which will be output on `SC.CV`/`SC.TR` 1..8, and velocity will be output on `SC.CV` 17..24).

**important**: orca's heart acts as an i2c leader. you shouldn't have other i2c leaders on the same i2c bus (such as teletype or faderbank in leader mode) - multi leader setups are not supported. you won't damage anything, but you will likely experience missing notes or modules locking up.