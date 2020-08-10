The Int Property is a integer variable. You can add a int variable to the Properties by writing a new comment over the variable with the syntax:
<br><br> **#STB-Input-{Space}-Int**
# Example
This Property is only displayed in the Panel.
```python
 #STB-Input-Panel-Int
 MyInt = 10
```
***

This Property is displayed in the Panel and also in the Dialog.
```python
 #STB-Input-Panel-Int /// #STB-Input-Dialog-Int
 MyInt = 8
```