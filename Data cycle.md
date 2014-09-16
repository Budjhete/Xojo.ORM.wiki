ORM is completely event-driven in the sense that it provides events definition to do and not do pretty much all actions possible. This is extremely useful for user confirmations.

Events are raised before (ex. Saving) and after (ex. Saved). Returning True in the first event will not trigger the action. Once the action is triggered, you get the second event called.

A complete example of event-drived interface with ORM is shown in the Views folder.

The most important thing is to respect the event cycle. In this case, we have a simple interface with a button bFind and a text field tName. When you press on bFind, the model is loaded and tName contains mUser.name.

Let's say a user wishes to see the model 1 and presses a button to do so

```vb
bFind.Action
    mUser.Where("id", "=", 1).Find(pDatabase)
```

Calling Find on the model will trigger Finding, you may check if the user will not wipe the model if its changed

```vb
User.Finding As Boolean
    If mUser.Changed Then
         Dim pMessageDialog As New MessageDialog
         pMessageDialog.Title = "Clear your changes?"
         pMessageDialog.Description = "Do you want to clear your changes?"
         pMessageDialog.ActionButton.Caption = "Clear"
         pMessageDialog.AlternateAction.Caption = "Don't clear"
         pMessageDialog.AlternateAction.Visible = True
         // Logic is negative for events: return True not to trigger the action.
         Return pMessageDialog.ShowModal = pMessageDialog.AlternateAction
    End If
```

Found is called, it's time to present the model

```vb
User.Found
    tName.Text = Me.name
```