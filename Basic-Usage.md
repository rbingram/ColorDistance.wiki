# Overview
ColorDistance is a web service that provides a list of similar colors to a supplied color. By default it knows the 120 colors in the Crayola set found [here](http://www.colourlovers.com/web/blog/2008/04/22/all-120-crayon-names-color-codes-and-fun-facts), but you can add to/remove from the list.

# Find Similar Colors
### Example

    GET /ColorDistance/similarColors?rgb=125,75,15&threshold=7 HTTP/1.1  
    Host: {host}:{port}  
    Cache-Control: no-cache  
    Content-Type: application/x-www-form-urlencoded

Two important variables here.  

**threshold**: The max allowable distance between your color and any returned colors. This is a percent of the max possible distance. Integers between 1 and 100. (ColorDistance uses the CIE76 distance, which attempts to calculate color distance based on human perception. More on color distance [here](https://en.wikipedia.org/wiki/Color_difference))

**colorName/colorId/rgb/hex**: Use any of these options to specify a color. Rgb looks like 125,75,15. Hex looks like 0025AF. The service can give you color names and ids.

### Results
>     [
>       {
>         "delta": 5.827665556476125,
>         "name": "Sepia",
>         "rgb": "165,105,79",
>         "hex": "A5694F"
>       },
>       {  
>         "delta": 6.16393976650592,
>         "name": "Brown",
>         "rgb": "180,103,77",
>         "hex": "B4674D"
>       }
>     ]

The delta score is the same measure that the threshold variable uses.

# Add New Color
### Example
    POST /ColorDistance/color HTTP/1.1  
    Host: {host}:{port}  
    Cache-Control: no-cache  
    Content-Type: application/x-www-form-urlencoded  
    
    name=New+Color&rgb=110%2C0%2C255

**name**: what you want the new color to be called. Must match the following regex: (/^[A-Za-z0-9 \.]+$/)    
**rgb**: standard rgb decimal values (0,0,255 for blue)

### Result
>     {  
>       "name": "New Color",  
>       "rgb": "110,0,255",  
>       "hex": "6E00FF"  
>     }

# Delete Color
### Example

    DELETE /ColorDistance/color HTTP/1.1
    Host: {host}:{port}
    Cache-Control: no-cache
    Content-Type: application/x-www-form-urlencoded
    
    id=1,2,3,200

### Results

>     {"deletedIds":"1, 2, 3","missingIds":"200","malformedIds":""}

#View Color List (And Grab IDs/Names)
Viewing the entire list is currently the only way to grab a color's name or id.

### Example

    GET /ColorDistance/color HTTP/1.1
    Host: {host}:{port}
    Cache-Control: no-cache
    Content-Type: application/x-www-form-urlencoded

### Results

>     [
>       {
>         "name": "Almond",
>         "rgb": "239,219,197",
>         "hex": "EFDBC5",
>         "id": 28
>       },
>       {
>         "name": "Antique Brass",
>         "rgb": "205,149,117",
>         "hex": "CD9575",
>         "id": 19
>       },
>       {
>         "name": "Apricot",
>         "rgb": "253,217,181",
>         "hex": "FDD9B5",
>         "id": 26
>       },...