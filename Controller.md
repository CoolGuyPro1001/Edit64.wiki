# Controller
Resembles a controller using inputs from a keyboard or a game controller. Uses SDL (*Simple DirectMedia Library*) for input events.

Type: Class
Path: <Controller.h>

## Constructors
* [Controller](#controller)()

## Variables
* std::map<std::string, ButtonAction> *button_actions*
* std::map<std::string, StickAction> *stick_actions*

## Functions
* *void* [BindButtonPress](#bindbuttonpress)(std::string name, std::function<void()> button_press_function)
* *void* [BindButtonRelease](#bindbuttonrelease)(std::string name, std::function<void()> button_release_function)
* *void* [BindStickX](#bindstickx)(std::string name, std::function<void(StickEventX)> stick_x_function)
* *void* [BindStickY](#bindsticky)(std::string name, std::function<void(StickEventY)> stick_y_function)
* *void* [PollEvents](#pollevents)()
* *void* [SetButtonController](#setbuttoncontroller)(std::string name, SDL_GameControllerButton button)
* *void* [SetButtonKeyboard](#setbuttonkeyboard)(std::string name, SDL_KeyCode key)
* *void* [SetStickController](#setstickcontroller)(std::string name, bool use_right_stick)
* *void* [SetStickKeyboard](#setstickkeyboard)(std::string name, SDL_KeyCode up_key, SDL_KeyCode down_key, SDL_KeyCode right_key, SDL_KeyCode left_key)

***

<a name="bindbuttonpress"></a>
### BindButtonPress
* Description: Binds a key/button press event from a button action to a function.
* Parameters: 
    * *std::string* **name** (Button action name to call from)
    * *std::function<void()>* **button_press_function** (Function to call when event occurs)

<a name="bindbuttonrelease"></a>
### BindButtonRelease
* Description: Binds a key/button release event from a button action to a function.
* Parameters: 
    * *std::string* **name** (Button action name to call from)
    * *std::function<void()>* **button_release_function** (Function to call when event occurs)

<a name="bindstickx"></a>
### BindStickX
* Description: Binds a x axis change event to a function. For keyboards, this binds the choosen right and left keys.
* Parameters: 
    * *std::string* **name** (Stick action name to call from)
    * *std::function<void(StickEventX)>* **stick_x_function** (Function to call when event occurs)

<a name="bindsticky"></a>
### BindStickY
* Description: Binds a y axis change event to a function. For keyboards, this binds the choosen up and down keys.
* Parameters: 
    * *std::string* **name** (Stick action name to call from)
    * *std::function<void(StickEventY)>* **stick_y_function** (Function to call when event occurs)

<a name="pollevents"></a>
### PollEvents
* Description: Polls any input events from SDL, calling a specific binded function if a specific event occurs.

<a name="setbuttoncontroller"></a>
### SetButtonController
* Description: Sets the game controller button of a button action.
* Parameters: 
    * *std::string* **name** (Button action name to set)
    * *SDL_GameControllerButton* **button** (The game controller button to use)

<a name="setbuttonkeyboard"></a>
### SetButtonKeyboard
* Description: Sets the keyboard key of a button action.
* Parameters: 
    * *std::string* **name** (Button action name to set)
    * *SDL_KeyCode* **key** (The keyboard key to use)

<a name="setstickcontroller"></a>
### SetStickController
* Description: Sets the game controller analog stick. Choosen between right or left stick.
* Parameters: 
    * *std::string name* (Stick action name to set)
    * *bool* **use_right_stick** (True if setting setup right stick, else setting setup left stick)

<a name="setstickkeyboard"></a>
### SetStickKeyboard
* Description: Sets four keys that will act as directional inputs.
* Parameters: 
    * *std::string* **name** (Stick action name to set)
    * *SDL_KeyCode* **up_key** (Key for up direciton)
    * *SDL_KeyCode* **down_key** (Key for down direciton)
    * *SDL_KeyCode* **right_key** (Key for right direciton)
    * *SDL_KeyCode* **left_key** (Key for left direciton)
