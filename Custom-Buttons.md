As the name implies this module allows the user to make custom buttons, because it's just easier to click a button than to have to write the code.

## Methods

### create_custom_button
Arguments:
* button_text (String)
* button_fn (Function)
* setup_fn (Function, optional)

Creates a button with text `button_text`, which when clicked performs `button_fn`  
If given `setup_fn` will run right after the button is created, it's first argument will be the button element.