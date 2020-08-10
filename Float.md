The Float Property is a float variable. You can add a float variable to the Properties by writing a new comment over the variable with the syntax:
<br><br> **#STB-Input-{Space}-Float**
<br><br> Note: The number needs to be of type float. "10.0" is correct, "10" not 
# Example
This Property will be shown in the Panel only
```python
 #STB-Input-Panel-Float
 MyFloat = 10.0
```
***

This Property will be shown in the Panel and also in the Dialog when you pressed the button
```python
 #STB-Input-Panel-Float /// #STB-Input-Dialog-Float
 MyFloat = 8.0
```