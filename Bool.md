The Bool Property is a boolean value variable. You can add a boolean value variable to the Properties by writing a new comment over the variable with the syntax:
<br><br> **#STB-Input-{Space}-Bool**
# Example
This Property is only displayed in the Panel.
```python
 #STB-Input-Panel-Bool
 MyBool = True
```
***

This Property is displayed in the Panel and also in the Dialog.
```python
 #STB-Input-Panel-Bool /// #STB-Input-Dialog-Bool
 MyBool = False
```