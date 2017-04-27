Welcome to the M101P-MongoDB4Developers wiki!

(N.B. Please install MongoDB 3.2.x. We will use MongoDB 3.2 for this course.)

**##Chapter 1:Introduction**
* A) (Videos) [Welcome to M101P](https://youtu.be/VB0ShLzNMRM) 
***Quiz --> [A](https://github.com/lmatarazzi/M101P-MongoDB4Developers/wiki/QUIZ)*** 
* B) (Videos) [What is MongoDB](https://youtu.be/L-v-PBVLSe4)
* C) (Videos) [Overview of Building an App with MongoDB](https://youtu.be/_e0J06elxb8)
* D) (Videos) [Installing MongoDB MAC ](https://youtu.be/_WJ8m5QHvwc)
* E) (Videos) [Installing MongoDB WIN ](https://youtu.be/sBdaRlgb4N8)
* F) (Videos) [JSON](https://youtu.be/YgE9GugiB58)
***Quiz --> [F](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/F.Quiz.JPG)***
* G) (Videos) [BSON](https://youtu.be/Iun2ei_XlWw)
***[ASSERT](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/G.ASSERT.JPG)***
* H) (Videos) [Intro to Creating and Reading Documents](https://youtu.be/8To9enkSUHI)
* I) (Videos) [Application Architecture Overview](https://youtu.be/vHmoNiXUBQs)
* L) (Videos) [Installing Python (windows)](https://youtu.be/kQpJYH_g_Ag)
* M) (Videos) [Introduction to Bottle Web Framework](https://youtu.be/FMBHl_vTZh4)
* N) (Videos) [Installing Pymongo](https://youtu.be/vSA7S2xoOn8)
* O) (Videos) [Hello world, Mongo Style](https://youtu.be/WKHPzT7KoAA)
* P) (Videos) [Hello world on a Web Server](https://youtu.be/OeN_ZOwII7w)
* Q) (Videos) [Introduction to Our Class Project, The Blog](https://youtu.be/ePi3kDoexoM)
* R) (Videos) [Blog in Relational Tables](https://youtu.be/boR2y9MHCa0)
***Quiz --> [R](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/R.ASSERT.JPG)***
* S) (Videos) [Blog in Documents](https://youtu.be/ZjwCzyqKVdY)
***Quiz --> [S](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/S.ASSERT.JPG)***
* T) (Videos) [Introduction to Schema Desing](https://youtu.be/6XE3wZCPiZ8)
***Quiz --> [T](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/T.ASSERT.JPG)***
* U) (Videos) [Introduction to python](https://youtu.be/-cAtffa59FM) 
***Quiz --> [U](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/U.Quiz.JPG)***
* V) (Videos) [Python List](https://youtu.be/H1BOYfbnPq8) 
***Quiz --> [V](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/V.Quiz.JPG)***
* Z) (Videos) [Python Lists,Slice Operator](https://youtu.be/vNyIZNWK0rw)
***Quiz --> [Z](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/Z.Quiz.JPG)***
* X) (Videos) [Python Lists, Inclusion](https://youtu.be/QXUMUvHB2Ws)
***Quiz --> [X](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/X.Quiz.JPG)***
* Y) (Videos) [Python, Working with Dicts](https://youtu.be/_AbCyE0uKmE)
***Quiz --> [Y](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/Y.Quiz.JPG)***
* W) (Videos) [Python: Dicts and Lists Together](https://youtu.be/9k1XvuoGdrk)
***Quiz --> [W](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/W.Quiz.JPG)***
* J) (Videos) [Python: for Loops, with Lists](https://youtu.be/zMqLCtf3ML4)
***Quiz --> [J](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/J.Quiz.JPG)***
* K) (Videos) [Python: for Loops, with Dicts](https://youtu.be/HHTICY6rUGI)
***Quiz --> [K](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/K.Quiz.JPG)***
* AA) (Videos) [Python: While Loop](https://youtu.be/TEdFAheS5UE)
* AB) (Videos) [Python: Function Calls](https://youtu.be/PizwcirYuGY)
* AC) (Videos) [Python: Exeception Handling](https://youtu.be/tA9MN7SEp94)
* AD) (Videos) [Bottle Framework: URL Handler](https://youtu.be/x5TlvbWxjL0)
* AE) (Videos) [Bottle Framework: Using Views](https://youtu.be/GUFDtACjFcc)
* AF) (Videos) [Bottle Framework: Handling Form Content](https://youtu.be/sUUT-gIS5ik)
* AG) (Videos) [Bottle Framework: Using Cookies](https://youtu.be/Wk_1Lz_-gk4)
* AH) (Videos) [Pymongo: Exception Processing](https://youtu.be/PQcw61hVTJM)        
#### Home Work 1.1
Install MongoDB on your computer and run it on the standard port.
Download the HW1-1 from the Download Handout link and uncompress it.
Use mongorestore to restore the dump into your running mongod. 
Do this by opening a terminal window (mac) or cmd window (windows) and navigating to the directory 
so that you are in the parent directory of the dump directory (if you used the default extraction method, 
it should be hw1/). Now type:

	mongorestore dump

Note you will need to have your path setup correctly to find mongorestore.

Next, go into the Mongo shell, perform a findOne on the collection called hw1 in the database m101. 
That will return one document. 
Please provide the value corresponding to the "answer" key from the document returned.

hint: if you got back a document that looks like { "_id": 1234, "answer": 2468 }, you would put in 2468 (with no spaces) for your answer.
This is not the correct number; 
you should get a different number.
 
[Solution 1.1](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/HW1.1)

#### Home Work 1.2
 
[Solution 1.2](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/HW1.2)

#### Home Work 1.3 

[Solution 1.3](https://github.com/lmatarazzi/M101P-MongoDB4Developers/blob/master/WEEK_1/HW1.3)

**##Chapter 2:CRUD**

**Chapter 3:Schema Design**

**Chapter 4:Performance**

**Chapter 5:Aggregation Framework**

**Chapter 6:Application Engineering**
