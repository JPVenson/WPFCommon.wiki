# The base of every MVVM pattern.
## ThreadSaveViewModelActor
The ViewModelBase inherts from ThreadSaveViewModelActor, the base class for all ViewModel components of WPFToolsAwesome. The ThreadSaveViewModelActor can enqueue actions into an set dispatcher and can also track what Dispatcher to use. This is very important in an multi Dispatcher process. The ThreadSaveViewModelActor main functions are the ThreadSaveAction(Action action) and BeginThreadSaveAction(Action action). Both take care of the state of the dispatcher and will also prevent oversubscription.
> Oversubscription.
> When an operation enqueues another operation while the subscribing operation is already executing inside the Dispatcher Thread. This uses far more resources as necessary as the operation can be executed directly within the callers context instead of bothering the Dispatcher

Also all actions enqueued via Begin/ThreadSaveAction are all enqueued into the Dispatcher as DataBind priority. This helps keeping your WPF application responsible.

## ViewModelBase
### MVVM basics
This class should be one of the two base classes every ViewModel should inhert. It contains the Implimentations of INotifyPropertyChanged & INotifyPropertyChanging. Directly implimented are they as SendPropertyChanged(string|Expression) and SendPropertyChanging(string|Expression) and both are using the CallerMemberNameAttribute. There are extensions that functions as alias for these methods that cover most variants of those names like "RaisePropertyChanged", "OnPropertyChanged", "FirePropertyChanged".
### Changetracking
VMB also contains an ChangeTracking mechanism that is covered by the IAcceptPendingChange interface. To use this Interface you must use the SetProperty method to set your properties.

Example:
```
private string _text;
public string Text
{
	get { return _text; }
	set { SetProperty(ref _text, value); }
}
```

Then you can attach yourself to the PendingChange event of that given VMB and use the Cancel property of that event arg to cancel the property setting operation. The same event arg contains also the new value and the property name.

### DeferedNotification
Sometimes you want to make a lot of changes in bulk to a VM. In that case its better to turn of the event handling of the INPC event and resume it later. This is implemented directly into the VMB by using the `DeferNotification `and `ResumeNotification `methods. 