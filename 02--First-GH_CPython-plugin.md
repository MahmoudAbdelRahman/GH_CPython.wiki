# 1- Download and install GH_CPython
1. You can download GH_CPython either from [GitHub](https://github.com/MahmoudAbdelRahman/GH_CPython) or [Food4Rhino](http://www.food4rhino.com/app/ghcpython), download [GH_CPython.zip](https://github.com/MahmoudAbdelRahman/GH_CPython/blob/master/GH_CPython.zip) file, then unzip it, and copy its contents which are: `GH_CPython.gha` and `FastColoredTextBox.dll` into grasshopper libraries' folder, usually this folder exists at the following location: 

`C:\Users\[YourComputerName]\AppData\Roaming\Grasshopper\Libraries\`

2. Open Rhino **as administrator**.
3. Once you run grasshopper, you will notice a new dialogue box 'locatePython' asking you to specify your preferred Python interpreter as follows: 

![image](https://user-images.githubusercontent.com/6969514/29321178-df6db55e-81d9-11e7-917b-f6cb8ef00c41.png)

In my case, it has a default value of `C:\Python27\Python.exe` and I'm OK with that. 

4. Congratulations! , now you have successfully installed GH_CPython. Now, where can you find this component? 

* You will find this component at **Maths**>**Scripts**>**GH_CPython**
* Or, you can double click on the Grasshopper canvas, and type `gh_cp..` it will appear.

![image](https://user-images.githubusercontent.com/6969514/29321407-a0728fb8-81da-11e7-9735-e328b689cbac.png)

***
# 2- Create your first GH_CPython plugin
Now you are ready to create your first plugin. 

1. create a new GH_CPython component by dragging and dropping it into the canvas, then right click and change its name to `FirstPlugin` 
![changename](https://user-images.githubusercontent.com/6969514/29321927-3c678e04-81dc-11e7-9d7c-993406203a53.png)
2. To start coding, double click on the component name or icon a new python editor widow will appear, this window has already some text, don't worry about the text, you can remove it if you wish, however, this text includes the description of the component as well as the description of inputs and outputs, we will clarify it in the following section.

![image](https://user-images.githubusercontent.com/6969514/29322249-2d4245c6-81dd-11e7-96c0-45a94f45e786.png)

3. Now, lets add new input before we write our code. To do this, continue zooming in until this marks appear `(+)`,`(-)`, to add new input, click on the addition cross mark. a new input will be added and automatically named `x`, you can change its name by right clicking on it and changing its name from the text box that appears on the top of the menu, but, I'll keep it as is.

![image](https://user-images.githubusercontent.com/6969514/29322450-ccbe41b8-81dd-11e7-827c-5aefcd15f933.png)

4. Now, lets add some variables to the component, for example, I'll add a panel to the `_input` input, a numerical slider to the `x` input, and a panel to the `output_` output , change the values as you like. 

![image](https://user-images.githubusercontent.com/6969514/29322701-acc869d2-81de-11e7-86c6-81ffc9afe806.png)

5. This is great!, now, lets start coding, I'll write these three lines of code: 
```Python
output_ = "My name is " + _input
output_ += "\n"
output_ += "I'm " + str(x) + " years old"
```

![image](https://user-images.githubusercontent.com/6969514/29322953-c8d6dfea-81df-11e7-9290-787d08d78b0f.png)

6. Now, lets change the icon of this component, for example, I'll use the following icon, notice that it should be a 24x24 pixel image. 
![firstplugin](https://user-images.githubusercontent.com/6969514/29323675-e78eea16-81e1-11e7-9b0c-8d3d3203cc93.png)
. Simply, drag and drop it into the center of your plugin. If it is 24x24 pixel image, it will be changed as follows:

![image](https://user-images.githubusercontent.com/6969514/29323827-4fabd3de-81e2-11e7-828a-6e676b3ba9f4.png)

7. Everything is almost done, however, you can add some extra features such as the description of the plugin, and the description of the inputs and outputs, this is very important to make your plugin readable and easily used. But first, What is the description of the component ? 
    * if you hovered your mouse over the component, a yellow panel will appear that indicate the name of the plugin and its function... the default text is  ` Description of the plugin Here \n Write here any thing... `

    * Also, if you hover your mouse cursor over any of the inputs or outputs, a similar window will appear indicating the description of the input or output. 

![image](https://user-images.githubusercontent.com/6969514/29324132-62de8b3a-81e3-11e7-989b-7d3ae9f6103e.png)

8. To change the default description of the component, we will add these lines of code at the beginning of the python editor ** Then click on test or close button so that changes take effect**: 
```Python
# First Plugin
"""
[desc]
First Plugin:
This is my first GH_CPython plugin 
[/desc]
"""
```
![image](https://user-images.githubusercontent.com/6969514/29324723-6f84e45e-81e5-11e7-801f-bc14248513ee.png)

9. To add description to the inputs or outputs, we will put each input description inside the following tag:
    * for inputs,  `<inp>` inputname : description `</inp>`
    * For outputs, `<out>` outputName: description `</out>`

So, the above code will be updated to the following:

```python
# First Plugin
"""
[desc]
First Plugin:
This is my first GH_CPython plugin 
[/desc]

<inp>
_input: This is the input descripton 
    It is a string that contain the userName
</inp>

<inp>
x: This is an integer indicating the age of the
user default value is 30.
</inp>

<out>
output_ : This is a string showing username
and age in two senteses.
</out>
"""
```

![image](https://user-images.githubusercontent.com/6969514/29325197-30661944-81e7-11e7-9de7-ee8cd4a4e800.png)

10. Finally, to save your Firstplugin, click on the component, then go to `File > Create user object` a new window will appear as shown change the `Category` name to `FP` and the `Sub-Category` to `pluginNo01` or any other names then click on `Ok`

![image](https://user-images.githubusercontent.com/6969514/29325321-7e32a3b8-81e7-11e7-8a27-4952319281dc.png)

Congratulations!!!, you will notice a new tab called `FP` has appeared on the `Component Tabs`: 
![image](https://user-images.githubusercontent.com/6969514/29325593-973f3ff0-81e8-11e7-80ee-e0e0e8a9c7dc.png)

 
