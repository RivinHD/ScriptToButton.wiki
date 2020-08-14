The List Property is a list variable. You can add a list variable to the Properties by writing a new comment over the variable with the syntax:
<br><br> #STB-Input-{Space}-List
<br><br> The List Property is property which can handle all listed properties except the Object Property in a list.
<br> The maximal dimension size is 2D. If an element of the list is not manageable the element is displayed as a String Property.
# Example
This Property is only displayed in the Panel.
```python
 #STB-Input-Panel-List
 MyList = [11.0, True, [True, False]]
```
***

This Property is displayed in the Panel and also in the Dialog.
```python
 #STB-Input-Panel-List /// #STB-Input-Dialog-List
 MyList = [3,5,['dog',('dog', 'cat', 'rat', 'sheep')], True, 10.0]
```