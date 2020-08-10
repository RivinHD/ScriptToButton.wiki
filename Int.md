The Int Property is a integer variable. You can add a Int variable to the Properties by writing a new comment over the variable with the syntax:
<br><br> **#STB-Input-{Space}-Int**
# Example
This Property will be shown in the Panel only
```python
 #STB-Input-Panel-Int
 MyInt = 10
```
***

This Property will be shown in the Panel and also in the Dialog when you pressed the button
```python
 #STB-Input-Panel-Int /// #STB-Input-Dialog-Int
 MyInt = 8
```