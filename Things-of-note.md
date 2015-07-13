A few things of note.

***

The web service was built using restlet.

org.ingram.color.web.ColorDistanceApp.java declares the service and attaches resources.  
org.ingram.color.web.ColorResource.java handles the incoming calls to /color.  
org.ingram.color.web.SimilarColorsResource.java handles the incoming calls to /similarColors.

***


I went ahead and used hibernate for persistence. Overkill, but I wanted to play with it some more. It may have come back to haunt me -- I was running into cache/lazy loading issues, but I think I've fixed most of those.

***


The code frequently needs to change between color spaces. Consequently, doing so is very easy. See the org.ingram.color.space package. Currently 3 spaces are implemented -- RGB, XYZ, and LAB. All are necessary for converting from RGB (which is the output format) to LAB (which is used in the CIE76 distance calculator). The colors are actually currently persisted in XYZ space, but switching that to RGB would be easy enough.


***

As alluded to above, color distances are calculated using CIE76. I'm no expert on color distance, but this seemed like the minimum acceptable distance measurement to use (assuming you care about distance based on human perception.) CIE94 and CIEDE2000 look like better measurements, but they're also a bit more complex. They were on my nice-to-have list, but they were triaged away. (And I'm not even sure if RBG-based distance is useful at all.)

***



Another thing triaged away was separate color lists. Awkward vestiges remain in the code, but I tried to make them invisible to the user.


***

Formulas for color space conversion came from here: http://www.easyrgb.com/index.php?X=MATH
Also useful: http://www.brucelindbloom.com/index.html?ColorDifferenceCalc.html
http://colormine.org/delta-e-calculator/

I honestly didn't have enough time to figure out what sort of impact the illuminant and the observer have on the calculations, so I just went with what seems to be the default -- illuminant: D65, observer: 2 degrees


***

I have a small, basic list of next steps (2 bugs and a few improvements) in the project's issues section.