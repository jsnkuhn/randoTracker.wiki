Welcome to the randoTracker wiki!

# game
- name="Dragon Warrior Rando 2p"

- Font="Warrior Quest I and II"
name of the font to use for all text on page (no file path is needed if the font is in the "font" folder)

- players="2"
number of players to place on the page. Number of icon areas.

- background="dwr\chaos-layout-puzzle-slime.png"
relative file path of the image to be used as background 

- shortname="DWR2P"
required for server connection

### players

- fontSize="16"
font size (in pixels) of the players names

- width="410"
width (in pixels) of the space avaiable for the players names

- height="50"
height (in pixels) of the space avaiable for the players names

- finalWidth="162"
width (in pixels) of the space avaiable for the players final time

- finalHeight="50"
height (in pixels) of the space avaiable for the players final time

- finalFont="16"
font-size (in pixels) of the players finishing time

- speakerHeight="32"
defines the height and width (it's a square) of the speaker icon used to show which player's audio is being used

- fontColor="#000000"
hex (3 or 6) named colors
- fontShadowColor="#DFF8D0"

- finalFontColor
- finalFontShadowColor
		
#### player 

- visible="true"

- locX="16"
horizontal location of the left side of the player name area

- locY="470"
vertical location of the top of the player name area

- picX="16"
horizontal location of the left side of the tracker icon area

- picY="537"
vertical location of the top of the tracker icon area

- finalX="294"
horizontal location of the left side of the players final time area

- finalY="529"
vertical location of the top of the players final time area

- audioX="361

- audioY="467"

### mic 

- visible="true"
- fontSize="11"
- locX="470"
- locY="540"
- width="340"
- height="22"
- fontColor="#000000"
hex (3 or 6) named colors
- fontShadowColor="#DFF8D0"

### clock

- visible="true"
- fontSize="16"
- locX="480"
- locY="478"
- width="240"
- height="24"
- fontColor="#000000"
hex (3 or 6) named colors
- fontShadowColor="#DFF8D0"

### pictures 

- xGap="0"
- yGap="2"
- xSize="55"
- ySize="55"
- xNumber="5"
how many icon wide the grid is

#### picture

- src="ffr\lute.png"
- transparentClickable="false"

##### state
multi-state images

- src="dwr\item\staff-no.png" />

### backgrounds

- playerSpecific="false"

#### background
- file="ffr\bg-grass.png"
- name="Overworld"

### logo

- file="ffr\logo-trans.png"
- locX="1136"
- locY="666"
- width="144"
- height="64"

### freetext

- visible="true"
- fontSize="12"
- locX="200"
- locY="656"
- width="340"
- height="20"

### neutralPics
can have multiple

- xGap="8"
- yGap="8"
- xSize="32"
- ySize="32"
- xNumber="4"
- locX="572"
- locY="668"

#### neutralPic

- repeat="4"
			
##### state

- src="ffr/open2.png"
