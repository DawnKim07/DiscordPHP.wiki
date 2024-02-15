# Main Concept

 - Message Components(called 'Compenents' below) are a framework for adding interactive elements to the messages your app or bot sends.
 - Components are of a field on the [Discord\Channel\Message] object.
 - There are 'Component Containers' used to include components.

# Custom ID

> Every components must have a custom ID(as parameters, 'custom_id') except for special cases.

 - Custom IDs are free to be defined by you just as it is 'custom'.
 - Custom IDs are used to indicate the right component when interacting.

# <a id="discord-channel-message-components-buttons">Discord\Channel\Message\Components\Buttons</a>

## Concepts

> This Subclass itself is used as a pack of buttons.

 - Buttons are displayed under messages, and you can interact by clicking them.
 - There are 5 styles of buttons: <br/>
   ![image](https://github.com/Xero-L/DiscordPHP/assets/147680492/e1128e13-df02-4c96-96bc-cd786aa2030b)
 - On every button click, your bot will receive an [Discord\Interaction](#discord-interaction) object.

## Functions

### add()

> - You can use this function up to 5 times before you use [set()] function of Discord\Channel\Message\Components class.
> - Non-link buttons **must** have a 'custom_id', and **must not** have a 'url'.
> - Link buttons **must** have a 'url', and **must not** have a 'custom_id'.
> - Link buttons do not send an interaction to your bot when clicked.

 - Syntax : **add(int $style, ?string $label, ?\Discord\Emoji $emoji, ?string $custom_id, ?string $url, ?bool $disabled)**
 - Usage : Adds a button to the current object.
 - Parameters :
   - style : **[int|[Button Style](#button-style)]** A button style
   - label : **[string]** Text that appears on the button; max 80 characters
   - emoji : **[[Discord\Emoji](#discord-emoji)]** Partial object('name', 'id', and 'animated' needed only).
   - custom_id : **[string]** Developer-defined identifier for the button; max 100 characters
   - url : **[string]** 	URL for link-style buttons
   - disabled : **[bool]** Whether the button is disabled (defaults to false)
  
## Special Values

### Button Styles

 - **"Primary | 1"** : blurple colored
 - **"Secondary | 2"** : grey colored
 - **"Success | 3"** : green colored
 - **"Danger | 4"** : red colored
 - **"Link | 5"** : grey colored, navigates to a URL

# <a id="discord-channel-message-components-selectmenus">Discord\Channel\Message\Components\SelectMenus</a>

## Concepts

 - Select Menus provide options from a dropdown list in messages.
 - You can prompt a user to choose just one item from the list, or it can be fine to choose multiple ones.
 - There are 5 different select menus:
   - 'String Select Menu' allows you to define the options that appear in the list.
   - Other select menus(users, roles, mentionables, and channels) are auto-populated.

# <a id="discord-channel-message-components-textinputs">Discord\Channel\Message\Components\TextInputs</a>

## Concepts

 - Text Inputs are used to collect short or long formed texts.

# Functions

## add()

> You must pass at least one parameter among three to use this function.

 - Syntax : **add(?\Discord\Channel\Message\Components\Buttons $buttons, ?\Discord\Channel\Message\Components\SelectMenus $select_menus, ?\Discord\Channel\Message\Components\TextInputs $text_inputs)**
 - Usage : Adds all subcomponents to a container, and also adds the container to the queue.
