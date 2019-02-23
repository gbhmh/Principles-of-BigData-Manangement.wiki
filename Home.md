
 
PRINCIPLES OF BIG DATA MANAGEMENT

PHASE #1 
 
TEAM MEMBERS:
              
              Gopi Chand Bodepudi (gbhmh@mail.umkc.edu) - 16278459

              Vasudeva Madala (vmcpq@mail.umkc.edu) - 16280569

              Sravan Kumar Pagadala (spvmc@mail.umkc.edu) - 16280777

Github Link of the Project: 

https://github.com/gbhmh/Principles-of-BigData-Manangement

Objective: 

• The principle point of this stage is to develop a system to store, analyze, and visualize Twitter’s tweets
. 

• Tasks: 

1. Collect Tweets using Twitter’s Streaming APIs in any format preferred JSON. 

2. Extract all the hashtags and URLs in the tweets and store the content substance (e.g. tweet's content) from the information into a document in HDFS. 

3. Run a Word Count program in Apache Spark and Hadoop on the content document and collect the output and log files from Hadoop 

Applications/Software’s Used: 

Twitter Developer Account, Apache Spark, Python, Java Eclipse, Hadoop. 

Collecting tweets from Twitter: 

• Firstly, we have made an developer account in Twitter utilizing beneath connect. https://apps.twitter.com/ 

• Below are the factors that contains the client certifications to get to Twitter API 

ACCESS_TOKEN = “2219941182-hJEd5re1y7lbZmVlyZySZvVsJf88fP6um3SsC3r" 

ACCESS_SECRET = " BntHym97rzCisKS3BFXqrBgQbgokklZEBcqHXixGJQtX8 " 

CONSUMER_KEY = " 187ztf3hxmT3Nm3YonFzcAvEB " 

CONSUMER_SECRET = “hTqPaSjNXw21GXmPCey6CZBCZRoO1EbTkbVO4zMv77kN8Ikq0P "



We have composed python program that is utilized to bring tweets in JSON design. 

(twitter.py) 

Link: https://github.com/gbhmh/Principles-of-BigData-Manangement/tree/master/phase1/source/python%20programs


![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/extracting%20tweets.JPG)



• The extricated record in JSON arrange contains all the tweet points of interest, for example, id, created at, text, profile_background_image_url and so forth. 

• From JSON tweets record just the hashtags, url’s content substance is extricated utilizing Python programs.
 (twitter1.py and twitter2.py) 

Link : https://github.com/gbhmh/Principles-of-BigData-Manangement/tree/master/phase1/source/python%20programs

. The extracted files are at :

 https://github.com/gbhmh/Principles-of-BigData-Manangement/tree/master/phase1/source/twitter%20files

Store the extracted files from the data into a file in HDFS. 

![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/jps%20command.JPG)

• The data is moved from local to HFDS. 

• First a folder is made in HDFS and the document is moved from local to HDFS utilizing underneath order. 

Make directory in local: hdfs dfs -mkdir -p /hadout

Move file from local to HDFS: hdfs dfs -put C:\Python27\FileOutput_hash1.txt / hadout / hadout.txt

Now we have run Wordcount program using the jar files that are obtained from Madreduce program written in Eclipse IDE  using Java

Command : hadoop jar C:/Users/purnak/Desktop/jab/javjar.jar WordCount /hadout /outputh


![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/log1.JPG)

![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/log2.JPG)


once run is successfull u can see the two files in output

        command: hdfs dfs -ls /outputh --> Here two files will be displayed.

![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/files%20in%20outputh.JPG)
	
Finally the wordcount output will watch by using the following command.

        command: hadoop fs -cat /outputh/part-r-00000

![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/wordcount%20hadoop%20output.JPG)
	
Copy output to local space 

		Command: hdfs dfs -copyToLocal /outputh/part-r-00000 C:/Users/purnak/Desktop/jabout

![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/hdfs%20to%20local%20op.JPG)


![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/hadoop%20directory.JPG)


![](https://github.com/gbhmh/Principles-of-BigData-Manangement/blob/master/phase1/Screenshots/Hadoop%20output%20directory.JPG)


Run a Word Count program in Apache Spark on the extracted file

• Then, after running the word count example on Hadoop, now it’s time to run the same word count example using Apache Spark. 

• The output obtained from the word count running on Apache Hadoop is almost similar to the output obtained from Apache Spark except the minor differences. 

The command used for to run wordcount in scala is :

![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/spark%20command.JPG)

Output files are stored in local system after the execution of the above command

Spark directories are 

![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/spark%20dir-1.JPG)


![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/spark%20dir-2.JPG)


![](https://raw.githubusercontent.com/gbhmh/Principles-of-BigData-Manangement/master/phase1/Screenshots/spark%20dir-3.JPG)

		
       

