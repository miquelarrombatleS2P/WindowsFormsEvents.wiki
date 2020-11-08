7. What events from a TextBox could you use to build an autocomplete (auto fill) search control based on the text the user inputs in the TextBox?

We can use the following:

**AutoComplete events**

* BeforeAddItem: Handles when a new item is about to be added.

* AutoCompleteCustomize: Handles to customize the auto completion.

* AutoCompleteItemBrowsed: Handles when you select an item from the list of possible matches when the AutoComplete is set to AutoSuggest.

* AutoCompleteItemSelected Event: Occurs when a new item is selected when the AutoComplete mode is set to AutoSuggest.

* DropDownClosed: Occurs when the AutoComplete dropdown is closed.

* DropDownDisplayed: Occurs when the AutoComplete dropdown is displayed.

* MatchItem: Provides a custom matching routine for the current value in the editor control.

* PreMatchItem: Handles before the AutoComplete component performs a matching operation for the current text content of the active editor control.

* TargetChanging: Occurs when the editor control of the AutoComplete component changes.
