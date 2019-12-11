# Constructor

VAGFISWriter(uint8_t clkPin, uint8_t dataPin, uint8_t enaPin) //Constructor, parameters: 1st: clock pin, 2nd: data pin, 3st: enable pin

# Destructor
~VAGFISWriter()


# Functions to initialize screen

## void begin()

This just do initialize of pins clk,data and enable, set enable line low and input clk/data output with pullup

## void reset(uint8_t mode) //default mode is 0x82 => red on black

Call this to disable graphic mode

## void initScreen(uint8_t mode,uint8_t X,uint8_t Y,uint8_t X1,uint8_t Y1)

Enter graphic mode(navi mode?) parameters are: 

 * mode - mode of initializing of screen

          0x80,0x81 - Initializing the screen without cleaning

          0x82 - screen initialization with cleaning, positive screen

          0x83 - screen initialization with cleaning, negative screen

 * X,Y - start coordinates
 * X1,Y1 - end coordinates 
 * from test, only fullscreen or halfscreen (middle one) can be initialized, based on this I made this two:
     * initMiddleScreen(uint8_t mode)
     * initFullScreen(uint8_t mode)

aliases:
initFullScreen       (the whole screen init, red on black)
initFullScreenFilled (the whole screen init, black text on red, whole screen is filled with red)
initMiddleScreen     (middle screen init, red text on black)

# Writing text

## void sendMsg(char msg[])
## void sendString(String line1="", String line2="", bool center=true); 

send message to upper part of screen while not in graphic mode, so while in "radio mode"

Parameters:
 * msg[] - array of chars, max size 16bytes
 * line1 or line2 - string to be displayed

## void sendMsgFS(uint8_t X,uint8_t Y,uint8_t font,uint8_t size,char msg[])

Send text message in graphic mode, parameters are:
 * X,Y - start coordinates
 * font - see <a href="">wiki page</a>
 * size - size of array msg
 * msg - array of chars, any lenght

## void sendStringFS(int x, int y, String line) - send strings while in graphics mode

## void sendRawData(uint8_t data[]); //fuction used internaly, 
## void sendKeepAliveMsg();  - send simple byte of data, so cluster stays in graphic mode and continue to show last picture/text displayed
## void displayOff(); - turn radio display off
## void displayBlank(); - clear displayed text on radio part of display (2upper lines)

## Display graphic
-  from the array (splitting the array to max 32byte packets, rest in 8bit packets)
    void GraphicFromArray(uint8_t x,uint8_t y, uint8_t sizex,uint8_t sizey,char data[],uint8_t mode);
-  using pointer to data array
    void GraphicFromArray(uint8_t x,uint8_t y, uint8_t sizex,uint8_t sizey,const char * const data,uint8_t mode);
-  pointer in PROGMEM
    void GraphicFromArray_P(uint8_t x,uint8_t y, uint8_t sizex,uint8_t sizey,const char * const data,uint8_t mode);

mode:

0x00 -> currently displayed picture on the cluster & array data (the bitwise AND)

cluster: 0011

data:    0101

result:  0001

0x01 -> currently displayed picture on the cluster ^ array data (the bitwise XOR)

cluster: 0011

data:    0101

result:  0110

0x02 -> currently displayed picture is simply overwritten with the data we send 

cluster: 0011

data:    0101

result:  0101

0x03 -> currently displayed picture on the cluster is bit-wise OR-ed with the data we send.

cluster: 0011

data:    0101

result:  0111

## Send graphic packet to cluster
- from array
    void GraphicOut(uint8_t x,uint8_t y, uint16_t size, char data[],uint8_t mode);
- using pointer to array
    void GraphicOut(uint8_t x,uint8_t y, uint16_t size, const char * const data,uint8_t mode);
- using pointer in PROGMEM
    void GraphicOut_P(uint8_t x,uint8_t y, uint16_t size, const char * const data,uint8_t mode);

x,y start coordinates

sizex,sizey dimentions

data  array with data

mode - how display data:

bit 0 -

1 = output as XOR with output area

bit 1 -

1 = output as standard

---------------------
bool sendRadioMsg(char msg[16]) send radio data, no navigation mode, simple radio mode