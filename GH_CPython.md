# Download and install GH_CPython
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
# Create your first GH_CPython plugin
Now you are ready to create your first plugin. 

1. create a new GH_CPython component by dragging and dropping it into the canvas, then right click and change its name to `FirstPlugin` 
![changename](https://user-images.githubusercontent.com/6969514/29321927-3c678e04-81dc-11e7-9d7c-993406203a53.png)
2. To start coding, double click on the component name or icon a new python editor widow will appear, this window has already some text, don't worry about the text, you can remove it if you wish, however, this text includes the description of the component as well as the description of inputs and outputs, we will clarify it in the following section.

![image](https://user-images.githubusercontent.com/6969514/29322249-2d4245c6-81dd-11e7-96c0-45a94f45e786.png)