Functions and Event Logs

1) Get login and logoff records from Windows Events  
![Screenshot 2025-01-29 142055](https://github.com/user-attachments/assets/9e0a7bd9-54f7-4a48-96f1-8c57fc9cec42)

2) We will create an empty array. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.

A) New object will have 4 properties for display:

1. Time: TimeGenerated obtained originally from event logs
2. Id: InstanceId obtained originally from event logs
3. Event: Depending on the the value of InstanceID it will be Logon or Logoff
4. User: It will be obtained from the ReplacementStrings (an array) obtained originally from event logs.

B) Event logs will be obtained for the last 14 days  
![Screenshot 2025-01-29 142133](https://github.com/user-attachments/assets/a80d3ee7-0515-4b0e-a9ca-79f2bd6276d3)

3) (Research how to do this) Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property. The result should look like this:
![Screenshot 2025-01-29 142339](https://github.com/user-attachments/assets/22515a04-4486-4e2b-8a64-de1221b0395a)

4) Turn your script into a function such that:
A) it will take 1 input variable and return the table of results.
B) The input is the number of days for which you will obtain the logs.
C) Call your function with the parameter and print the results on the screen
![Screenshot 2025-01-29 145325](https://github.com/user-attachments/assets/fb656171-aabb-40ce-916b-941a767a5bb1)

5) Create another function to obtain computer start and shut-down times. The returned object will have the same properties as your first function. Time, Id, Event, User
Note: The EventId you can use for shut-downs is 6006. Find the EventId for start yourself. 
1. Time: TimeGenerated obtained originally from event logs
2. Id: EventId (Not InstanceId) obtained originally from event logs
3. Event: Assign a custom string value based on EventId
4. User: You can use the constant value: "System" 
![Screenshot 2025-01-29 145132](https://github.com/user-attachments/assets/a8003141-8ebb-4439-9c3b-87d85b68c524)

6) Create another script file and use dot notation to call functions from your first script file. 
P.S. In the example below, two different functions were used to obtain shut-downs and starts. You can use a single function or two functions based on your choice.
![Screenshot 2025-02-05 140215](https://github.com/user-attachments/assets/26c357a5-538c-42d1-8648-4555714fe8ad)

Instructions:
1- Upload your final script files to GitHub and share the link. 
2- Upload a screenshot of your final screen running. Show both code and results. Similar to the last screenshot shared in number 6