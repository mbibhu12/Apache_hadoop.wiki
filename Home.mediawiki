Welcome to the Apache_hadoop wiki!

**Hadoop single node**
 **For Word count**

1. Open terminal
2. Download the hadoop binary zip file using wget or curl command for 
   eg:-"wget/curl https://dlcdn.apache.org/hadoop/common/hadoop- 
   3.3.6/hadoop-3.3.6.tar.gz".
3. Extract the file in the same directory using tar for eg:-"tar -xvf 
   hadoop-3.3.6.tar.gz"
4. go to hadoop directory using "cd hadoop13.3.6" command
5. cross check to see if it is setup using "bin/hadoop" command
6. using cat command to make a file and write it "cat > read.txt"
7. run the map reduce application for word count "bin/hadoop jar 
   share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.6.jar wordcount 
   read.txt output".
8. Once its complete successfully run this command "ls output" to see 
   the output file generated.
9. run this to see the output "cat output/part-r-0000"