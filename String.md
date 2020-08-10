The String is a text variable. You can add a String variable to the Properties by writing a new comment over the variable with the syntax:
<br><br> #STB-Input-{Space}-String
# Example
This Property will be shown in the Panel only
```python
 #STB-Input-Panel-String
 MyString = "This is my text"
```
***

This Property will be shown in the Panel and also in the Dialog when you pressed the button
```python
 #STB-Input-Panel-String /// #STB-Input-Dialog-String
 MyString = "This is my text"
```