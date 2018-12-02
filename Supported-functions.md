# Constructor

VAGFISWriter(uint8_t clkPin, uint8_t dataPin, uint8_t enaPin) //Constructor, parameters: 1st: clock pin, 2nd: data pin, 3st: enable pin

# Destructor
~VAGFISWriter()


# Functions to initialize screen

## void begin()

This just do initialize of pins clk,data and enable, set enable line low and input clk/data output with pullup

## void reset(uint8_t mode)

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

# Writing text

## void sendMsg(char msg[])

send message to upper part of screen while not in graphic mode, so while in "radio mode"

Parameters:
 * msg[] - array of chars, max size 16bytes

## void sendMsgFS(uint8_t X,uint8_t Y,uint8_t font,uint8_t size,char msg[])

Send text message in graphic mode, parameters are:
 * X,Y - start coordinates
 * font - see <a href="">wiki page</a>
 * size - size of array msg
 * msg - array of chars, any lenght

void sendStringFS(int x, int y, String line) - send strings while in graphics mode

void sendRawData(uint8_t data[]);
    void sendKeepAliveMsg();
    void displayOff();
    void displayBlank();
    void GraphicFromArray(uint8_t x,uint8_t y, uint8_t sizex,uint8_t sizey,uint8_t data[],uint8_t mode);
void GraphicOut(uint8_t x,uint8_t y, uint16_t size, uint8_t data[],uint8_t mode,uint8_t offset);