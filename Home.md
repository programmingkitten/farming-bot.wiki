* **How to use**
_The bot is still in development and there is not an interface so you will need to setup things manually
In a couple days/weeks there will be an app which will make setting up the bot very easy. If you can't wait until then here's how to do it manually
_ 


* Tesseract is a python library that can extract text from an image. The bot screenshots the coords that are very 
recognizable because of a client called badlion. Most popular minecraft client. 
After you install tesseract replace the path to your tesseract path.
`pytesseract.pytesseract.tesseract_cmd = "C:/Program Files/Tesseract-OCR/tesseract.exe"`
Install tesseract from here https://github.com/UB-Mannheim/tesseract/wiki
Then all you need to do is change `
farmPoints = {
    'forward': -142,
    'backward': 47
}` where backward is the start of your farm and forward the end of your farm. This requires the Z coordinate.
_If your farm is in the x coordinate when going straight change_ `coordType == 'z'` to 'x'. Then just launch minecraft with the badlion client and enable coords, make the game to windowed pressed the minimize icon and enjoy
 

***


* **_Version 1 features_**

1. -> Change directions
2. -> Farm endless plots
3. -> Move mouse to correct position


***

* ### Version 2 update

1. -> Version 2 will have the following features:
2. -> Reaching the end of the farm the bot will go to the starting of it
3. -> If it glitches in a block it will go to the start of the farm
4. -> If the bot gets teleported by admin it will say something in chat and disconnect
5. -> If the bot gets frozen by admin the bot will detect that its unable to move and disconnect

***

**Expect huge changes in a couple days/weeks**!



https://user-images.githubusercontent.com/103516938/224353241-a8e62b9f-8b72-4b79-bc0e-f655d074255f.mp4
