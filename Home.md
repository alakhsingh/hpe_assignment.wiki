# HPE Assignment
## Requirements
* Python3 must be installed. 
* Node.js must be installed. It can be downloaded from `https://nodejs.org/en/download/`

## Working
* There are 3 parts of this project.
* * ### Python
* * File: thread.py
* * The python script takes in filemain.txt parses it and then starts each thread for each file in it. The threads will run concurrently and update the count of the words in a global dictionary and also the count from the respective file.
* * The program will create 3 files in total. 
* * * output.txt -> This will have all the data i.e. word count from all the files, metadata etc.
* * * output_100.txt -> This will have the top 100 most frequently occurred words from the file. 
* * * search.txt -> This file will be updated every time the user searches for a word.
* * * Make sure, `python3` keyword triggers python3.x. If you have python3.x version but is triggered using python, then go to hpe/hpe_assignments/hpe/index.js `python3` keyword is used in 2 places, replace those with `python`
* * ### Node.js
* * This is the backend server for the application. 
* * API call commands: `http://localhost:3000/` -> (GET request)This API call will return the count of all the words and count of the word in each file as a JSON object.
* * API call commands: `http://localhost:3000/search` -> (POST request) This API call requires a body `data = { search_item: this.state.search };` will return the count of the word requested.
* * ### React.js
* * This is a basic web UI where the user if searched blank will return top 100 most frequently occurring words.
* * If searched with a word, will return the details of that word. If the word is not present it will display an alert.

## Installation Procedure
* Create a folder `hpe`.
* Navigate inside hpe and execute `git clone git@github.com:alakhsingh/hpe_assignment.git`
* Navigate into hpe_assignment/hpe
* * ### Node.js
* * execute `npm install`
* * execute `node index.js`
* Open another terminal/command prompt and navigate to hpe_assignment/hpe_ui
* * ### React.js
* * execute `npm install`
* * execute `npm start` for Linux PC.
* * execute `npm start-pc` for windows PC.
* ### If you have any confusion, please follow this `https://drive.google.com/open?id=10Zw5mCHf2d29iQXgBC1oFvnQKnd8RFkL`
There are 2 important vidoes, setup1.mov and setup2.mov will help you set up the project.

## How to run
* * ### Web UI
* * Goto http://localhost:3001
* * Press search without any input. This will return the top 100 most frequently occurring words and their details.
* * Type any word to search the details of that specific word. If the word is not present in the input files, then it will result in displaying an error message.

* * ### Python
* * Goto terminal/command prompt.
* * command to run from terminal or cli = `python3 thread.py null` this command will display the count of all the words from all the files, their count in the respective file.
* * command to run from terminal or cli = `python3 thread.py <word>` this command will display the count of that specific word and the count of that word in each file. P.S replace <word> with any other word in harry potter series.
* * Example output
`(venv) alakh:hpe AlakhSingh$ python thread.py Harry`<br>
`{'data': [{'in_files': [{'count': 1503, 'file': 'file2.txt'},`<br>
                        `{'count': 1818, 'file': 'file3.txt'},`<br>
                        `{'count': 1213, 'file': 'file1.txt'},`<br>
                        `{'count': 2613, 'file': 'file6.txt'},`<br>
                        `{'count': 2929, 'file': 'file4.txt'},`<br>
                        `{'count': 3491, 'file': 'file5.txt'}],`<br>
           `'total_count': 13567,`<br>
           `'word': 'Harry'}],`<br>
 `'type': 'success'}`

## Instructions to run with a different input
* Make sure, you delete output.txt, output_100.txt
* Update the filemain.txt file and make sure those paths are accessible or you can add the files in the same directory as the python script and add just the file names.
* Make sure you have the files added in filemain.txt in the same path.

## Unit Test
* I have written a function in which I am going through each file and checking each line, one by one and count the words in it.
* `python3 thread.py test` will invoke the function and will display failed or passed status for all words and in the end will display the total failed and passed test cases.

## Assumption
* Input data is a file named `filemain.txt` which has the path of all the files which needs to be parsed for words.
* Each test input file has 7000 to 20000 lines in it. 
* The input files are Harry Potter books part 1 to 6.
* The most occurred server crash was when python is not installed correctly.
* The server needs `python3` keyword for running the python script.

## File generator
* I have written a file generator with name `fileGenerator.py`.
* If you open this file, you can see 2 key variables, num_files and num_words. num_files denotes the number of files to be created and num_words denotes the number of words per file. All the files are created in the same directory.
* This file will automatically create `filemain.txt` the input file required for the python script to run.

## Usual Errors
* If python3 is not found, the script will crash
* If the file path is not found then it will return null output.



