Deliverable-1: Make a little research and explain what the following lines of commands do (separately):

1- xmlstarlet format --html --recover 2>/dev/null
format(fo) formats XML documents, --html ensures the documents inputted are in HTML format, --recover trys to recover what is parsable and 2>/dev/null hides any errors that are produced.

2- xmlstarlet select --template --copy-of "//html//body//div//div//table//tr" 
(what is --copy-of and how is it different than --value-of)
select(sel) selects data or a queries XML documents, --template --copy-of"" prints a copy of the XPath expression which is "//html//body//div//div//table//tr". 
--copy-of prints a copy of the XPath expression --value-of will only print the value of the XPath expression.

Deliverable-2: Fix this problem and submit a screenshot of the contents of the courses.txt. It will be similar to this:
![image](https://github.com/user-attachments/assets/9c354601-32b0-4810-9684-b658682d0c59)

Deliverable-3: Complete the TODO items in assignment1.bash and submit your code to GitHub. Share your link.
![image](https://github.com/user-attachments/assets/e7533b19-c18e-4b00-9598-def51ec8e37d)
https://github.com/DubbBack/SYS-320-Tech-Journal/tree/main/week14

