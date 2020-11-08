6. If I click a line of a ListBox, do all the events Click, MouseClick, Enter, Leave, … trigger? Can only one action raise (trigger) several events?

All these events will not be done all at once but one after another. 

To connect multiple events to a single event handler
Add the other events you want to be handled to the manipulation clause.
Example:

Private Sub Button1_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles Button1.Click, Button2.Click  
Add the event handling code here.  
End Sub  

