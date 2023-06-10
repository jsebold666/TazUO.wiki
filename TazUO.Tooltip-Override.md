# Tooltip Overrides
This feature allows you to customize your tooltips exactly how you'd like to see them.

![image](https://github.com/bittiez/ClassicUO/assets/3859393/0bf60f31-94f1-432a-9eb6-c326053e9f67)

# Tooltip menu
Accessed via `Options -> TazUO -> Tooltips -> Tooltip override settings`

A little explanation of the menu:  
The first text box is the search text, properties containing this text will be replace with the second text box  
The second box can use the following commands:  
  `/c[red]` or `/c[#ffffff]` to set the color  
  `/cd` to return to normal color.  
  `/n` will add a blank line  
  `{1}` will insert the first number found in the property  
  `{2}` will insert the second number  
  `{3}` will insert the original property line  


The next few boxes are for min and max values (for properties with numbers like Weapon Damage 10 - 15).

The final drop down box is to match specific item layers (If you wanted to set up one Mana increase for armor, and one for jewelry for example)


ℹ️ The textboxes don't work very well with long texts, it's recommended to edit your text outside and paste it into the box if there's not enough space in the box.

ℹ️ Properties and overrides are processed from top to bottom, so for certain things like Spell Damage Increase and Damage Increase you would want Spell Damage Increase *higher* on your list than Damage Increase.

ℹ️ If you want to edit properties outside of the game, using the **Export** button and then using a semi-visual editor such as https://jsoneditoronline.org/ works well.

ℹ️ Certain gumps like Vendor Search do not give the client item serials/data, the only tell the client what images to show and what tooltips to show, so only your overrides with the `ANY` layer will be applied to them because we don't know what layer the item is.