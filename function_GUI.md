# 
This class represents a collection of mathematical functions
which can be presented on a GUI window and can be saved (and load) to file. The class is represented by an arraylist and implements functions.
***
# Main Function
![Functions](https://user-images.githubusercontent.com/57942113/70538134-45d08c00-1b6a-11ea-9c93-5d8299454cf5.jpg)
![Functions](https://user-images.githubusercontent.com/57942113/70538134-45d08c00-1b6a-11ea-9c93-5d8299454cf5.jpg)
 * [initFromFile(String file)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/Functions_GUI.java#L119)

The function gets a string that represent a name of a file with a collection of functions.The function init the function_GUI with this file, if the file does not exist or unreadable the function throws IOException.
* [saveToFile(String file)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/Functions_GUI.java#L150)

The function gets a string that represents the name of the file that is going to be saved,the function saves the collection of the functions in a file at the project.if the file is not writable the function throws IOException.
* [drawFunctions(int width, int height, Range rx, Range ry, int resolution)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/Functions_GUI.java#L173)

Draws all the functions in the collection in a GUI window using the given parameters for the GUI window and the range & resolution.
* [drawFunctions(String json_file)](https://github.com/GiladAmar1/Ex_1/blob/d61ce80f4d2da18cbb145f32c44e4126ba020bc9/src/myMath/Functions_GUI.java#L219)

Draw functions fron txt file and print the functions with defualt range.