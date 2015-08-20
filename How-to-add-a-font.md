## 1. Texture
Write with white all characters you want to use on a transparent background.  
Save the file as *.blp or *.tga. Width and height must be powers of two.

![texture](http://i.imgur.com/PxB8dDw.png)

## 2. Code
Open _special font.lua_ and set the path to your new texture.  
`local font = "Interface\\Addons\\special font\\font\\MYNEWTEXTURE.BLP"`

Next you need to set the coordinates for each character.  
`coords["c"] = {x1/x, x2/x, y1/y, y2/y}`
* c is the character you want to define
* x is the width of your texture
* x1 is the coordinate of the charcter's left side
* x2 is the coordinate of the charcter's right side
* y is the height of your texture
* y1 is the coordinate of the charcter's top
* y2 is the coordinate of the charcter's bottom

![](http://i.imgur.com/SVyTeiO.png)  

Set witdh and height

    local width = 48        --set default width
    if c == "1" then
        width = 13          --set special width for 1
    elseif c == "%" then
        width = 66          --set special width for %
    end
    
    local height = 70       --set default height
