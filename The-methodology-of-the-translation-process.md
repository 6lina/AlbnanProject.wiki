# Translate Voice to ArSL
**Start with:**
1) Microsoft Cognitive Speech Services will convert the audio in the video into text.
2) The text will undergo preprocessing, which includes tokenization, marking compound words, and removing punctuation marks. This process called [(Serch process).](https://github.com/6lina/AlbnanProject/wiki/The-methodology-of-the-translation-process#serch-process)
3) [CAMeL tools](https://github.com/CAMeL-Lab/camel_tools#readme) will be used to analyze the preprocessed text and extract its morphological features.
4) Based on the ArSL grammar book and with the assistance of specialists in ArSL, the analyzed text will be restructured to adhere to the structure of ArSL.


***

# Serch process
It is a process that occurs in the background of the program and contains a Word file that has Arabic letters or digits, but in sign language, and each letter or digit contains an ID number.

**But first, we need to define the text into:**
* compound word
* verb  
* digit

<p align="left">
  <img width="400" height="650" src="https://github.com/6lina/AlbnanProject/blob/main/White%20Colorful%20Modern%20Timeline%20Design%20Process%20Infographic.png">
</p>

each one of them has a separate file and all of them have the translation in sign language with ID number.
The word or a sentence will be taken as input from the video, after specifying the text identity we will go to the word file to compare the input letter with the letter in the file, if it's true the ID number will be returned to the 3D character to be applied, and this is the case with all words and sentences, the compound word, verb and digit.


$~~~~~~~~~~~$




[<img align="left" width="30" height="35" src="https://github.com/6lina/AlbnanProject/blob/main/%D8%AA%D8%B5%D9%85%D9%8A%D9%85%20%D8%A8%D8%AF%D9%88%D9%86%20%D8%B9%D9%86%D9%88%D8%A7%D9%86%20(1).png">](https://github.com/6lina/AlbnanProject/wiki)
