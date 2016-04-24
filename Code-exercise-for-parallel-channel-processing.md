Welcome to the CodeExercise wiki!

Class diagram --

![](http://oi66.tinypic.com/2a681gg.jpg)

How to run the code,

1. Check out the code to a local workspace.
2. Maven clean install
3. Go to target folder and run the following command,

java -cp datapair-core-0.0.1-SNAPSHOT.jar com.yogi.code.exercise.gateway.ExerciseGateway

You will get the following output,


 C:\work\CodeExercise\datapair-core\target>java -cp datapair-core-0.0.1-SNAPSHOT.jar com.yogi.code.exercise.gateway.ExerciseGateway <br>
 INCOMING CHANNEL CHANNEL_ONE :: Accepting Entry :: R1_1<br>
INCOMING CHANNEL CHANNEL_TWO :: Accepting Entry :: B2_6<br>
 SynchronousExecutionStrategy :: Adding entry R1_1 to queue<br>
SynchronousExecutionStrategy :: Adding entry B2_6 to queue<br>
 INCOMING CHANNEL CHANNEL_ONE :: Accepting Entry :: R1_2<br>
INCOMING CHANNEL CHANNEL_TWO :: Accepting Entry :: B2_8<br>
 SynchronousExecutionStrategy :: Adding entry R1_2 to queue<br>
SynchronousExecutionStrategy :: Adding entry B2_8 to queue<br>
 INCOMING CHANNEL CHANNEL_ONE :: Accepting Entry :: R1_3<br>
 SynchronousExecutionStrategy :: Adding entry R1_3 to queue<br>
 INCOMING CHANNEL CHANNEL_ONE :: Accepting Entry :: B1_4<br>
 SynchronousExecutionStrategy :: Found Pair {B1_4,B2_6}<br>
 INCOMING CHANNEL CHANNEL_TWO :: Accepting Entry :: R2_9<br>
 SynchronousExecutionStrategy :: Found Pair {R1_1,R2_9}<br>
 INCOMING CHANNEL CHANNEL_ONE :: Accepting Entry :: B1_8<br>
SynchronousExecutionStrategy :: Found Pair {B1_8,B2_8}<br>
 INCOMING CHANNEL CHANNEL_ONE :: Accepting Entry :: G1_5<br>
 SynchronousExecutionStrategy :: Adding entry G1_5 to queue<br>
 INCOMING CHANNEL CHANNEL_TWO :: Accepting Entry :: G2_10<br>
 SynchronousExecutionStrategy :: Found Pair {G1_5,G2_10}<br>
 INCOMING CHANNEL CHANNEL_TWO :: Accepting Entry :: B2_7<br>
 SynchronousExecutionStrategy :: Adding entry B2_7 to queue<br>
 INCOMING CHANNEL CHANNEL_TWO :: Accepting Entry :: R2_20<br>
 SynchronousExecutionStrategy :: Found Pair {R1_2,R2_20}<br>
 Incoming and accepted entries in sequence  - B2_6 - R1_1 - R1_2 - B2_8 - R1_3 - B1_4 - R2_9 - B1_8 - G1_5 - G2_10 - B2_7 - R2_20<br>
 Generated pair entries in sequence  - {B1_4,B2_6} - {R1_1,R2_9} - {B1_8,B2_8} - {G1_5,G2_10} - {R1_2,R2_20} <br>