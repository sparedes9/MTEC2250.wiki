[HOME](https://github.com/sparedes9/MTEC2250/wiki)

<h2>TOUCH SHIELD TUTORIAL</h2>

[COMPLETE PROJECT](https://github.com/sparedes9/MTEC2250/wiki/Final-Project)

Before writing any coding, you will need to add some files from [here](https://github.com/Seeed-Studio/Touch_Screen_Driver) and [there](https://github.com/Seeed-Studio/TFT_Touch_Shield_V2) to the ../Arduino/libraries

<h4><b>Arduino CODE: "TouchScreen Paint"</b></h4>

        #include <stdint.h>
        #include <SeeedTouchScreen.h>
        #include <TFTv2.h>
        #include <SPI.h>

        int ColorPaletteHigh = 30;
        int color = WHITE;  //Paint brush color
        unsigned int colors[8] = {BLACK, RED, GREEN, BLUE, CYAN, YELLOW, WHITE, GRAY1};
        // For better pressure precision, we need to know the resistance
        // between X+ and X- Use any multimeter to read it
        // The 2.8" TFT Touch shield has 300 ohms across the X plate

        TouchScreen ts = TouchScreen(XP, YP, XM, YM); //init TouchScreen port pins

        void setup()
        {
          Tft.TFTinit();  //init TFT library
          Serial.begin(115200);
        //Draw the pallet
          for(int i = 0; i<8; i++)
        {
          Tft.fillRectangle(i*30, 0, 30, ColorPaletteHigh, colors[i]);
          }
        }
        void loop()
        {
        // a point object holds x y and z coordinates.
          Point p = ts.getPoint();
          p.x = map(p.x, TS_MINX, TS_MAXX, 0, 240);
          p.y = map(p.y, TS_MINY, TS_MAXY, 0, 320);

        // we have some minimum pressure we consider 'valid'
        // pressure of 0 means no pressing!
          if (p.z > __PRESURE) {
        // Detect  paint brush color change
          if(p.y < ColorPaletteHigh+2)
        {
          color = colors[p.x/30];
        }
          else
        {
          Tft.fillCircle(p.x,p.y,2,color);
        }
      }//END CODE

After uploading the files to the libraries and restarting Arduino software and putting in the above code, here is how its would appear:

![onDraw](https://github.com/sparedes9/MTEC2250/blob/master/TouchDraw.jpg)

You can use a stylus or your fingers to draw onto the screen.

Here is how it looks with stylus and finger:

![onWrite](https://github.com/sparedes9/MTEC2250/blob/master/TouchWrite.jpg)

To Reset it, simply press the button on the bottom of Touch Shield.

![onReset](https://github.com/sparedes9/MTEC2250/blob/master/TouchReset.jpg)