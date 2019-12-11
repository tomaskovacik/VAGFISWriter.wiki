# Constructor

VAGFISWriter(uint8_t clkPin, uint8_t dataPin, uint8_t enaPin) 
 - parameters:
          clock pin
          data pin
          enable pin - for radio mode this pin must have hardware interrupt (INTx)

Destructor : ~VAGFISWriter() 


# Functions

## Begin

void begin()

Simle function which set mode for clock, data and enable pins, and set their init state.

## Initialise cluster screen

void initScreen(uint8_t X, uint8_t Y, uint8_t X1, uint8_t Y1, uint8_t mode)

Enter graphic mode, parameters are: 

 * mode - define mode for initialisation of the screen

          0x80,0x81 - Initializing the screen without cleaning (red on black)

          0x82 - screen initialisation with cleaning, positive mode (red on black)

          0x83 - screen initialisation with cleaning, negative mode (black on red)

 * X,Y - start coordinates
 * X1,Y1 - end coordinates 
 * from test, only fullscreen or halfscreen (middle one) can be initialized, based on this I made this two fuctions:

     * initMiddleScreen(uint8_t mode)
     * initFullScreen(uint8_t mode)
     * initFullScreenFilled()

initFullScreen/initMiddleScreen - without specifying mode will init the half/entire screen, red text on black background
initFullScreenFilled - init the entire screen, black text on red background, entire screen is filled with red
initMiddleScreen - middle screen init, red text on black background

void reset()
- call this to function to disable graphics mode and return cluster to default (onboard computer) mode. After reset only data accepted by the cluster is text send by sendMsg function. This mode is used primarily by radio to display station name and other information.

## Writing text

void sendMsg(char msg[])
void sendString(String line1="", String line2="", bool center=true); 

- writing text messages into the upper part of display while not in graphic/navigation mode.

Parameters:
 * msg[] - array of chars, max size 16bytes
 * line1 or line2 - the strings to be displayed

void sendMsgFS(uint8_t X,uint8_t Y,uint8_t font,uint8_t size,char msg[])

Send text message in graphic mode, parameters are:
 * X,Y - start coordinates
 * font - see <a href="">wiki page</a>
 * size - size of array msg
 * msg - array of chars, any lenght

void sendStringFS(int x, int y,uint8_t font, String line)
 - as previous function only for strings
 * line - string

void sendRawData(uint8_t data[])
 - fuction used internaly for sending data 

void sendKeepAliveMsg()
 - send simple byte of data, so cluster stays in graphic mode and continues to show last picture/text displayed

void displayOff()
 - turn radio  part of the display off (two upper lines), this state stays after exiting navi mode

void displayBlank()
 - clear displayed text on radio part of the display (two upper lines), this state stays after exiting navi mode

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