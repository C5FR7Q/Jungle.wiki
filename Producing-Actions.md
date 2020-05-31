Let's say you have some unstable UI logic, that shouldn't be restored in case of view being recreated. That logic shouldn't be stored in State, because State is about **only persistent** UI logic, that will be recreated. Well, for that cases Action exists. 

**What's a case?** 
<br>Simplest - displaying Toast or Snackbar. 
<br>More complex - displaying animation. In my point of view, restoring animation on view being recreated (for example, by rotation) is some kind of bad UX.

All you need to do is to override `produceAction` in the Store. It takes a Command, transforms to Action and passes the last one to your View. Take a look at the code below:

`MyAction`:
```kotlin
sealed class MyAction {
	object ShowToast : MyAction()
}
```
`MyStore`:
```kotlin
class MyStore() : Store<MyEvent, Nothing, MyAction>(...) {
	override fun convertEvent(event: MyEvent) = when (event) {
		MyEvent.MyButtonClicked -> ProduceActionCommand.ShowToast
	}

	override fun produceAction(command: Command) = when (command) {
		is ProduceActionCommand.ShowToast -> MyAction.ShowToast
		else -> null
	}

	sealed class ProduceActionCommand : Command {
		object ShowToast : ProduceActionCommand()
	}
}
```
`MyFragment`:
```kotlin
class MyFragment : Fragment(), MviView<Nothing, MyAction> {

	...

	override fun processAction(action: MyAction) {
		when (action) {
			is MyAction.ShowToast -> Toast.makeText(requireContext(), "Foo", Toast.LENGTH_SHORT).show()
		}
	}
}
```
It supposes to show Toast on Button click.

Action can be produced for Middleware's result too. But that case you should to produce new Command first. Let's get back to example with our Countries and its GetCountriesMiddleware:

`MyAction`:
```kotlin
sealed class MyAction {
	data class ShowError(val message: String) : MyAction()
}
```
`MyStore`:
```kotlin
class MyStore(...) : Store<MyEvent, MyState, MyAction>(...) {

	...

	override fun produceCommand(commandResult: CommandResult) = when (commandResult) {
		is GetCountriesMiddleware.Output.Failed -> ProduceActionCommand.ShowError(commandResult.error)
		else -> null
	}

	override fun reduceCommandResult(state: MyState, commandResult: CommandResult) = when (commandResult) {
		...
		is GetCountriesMiddleware.Output.Failed -> state.copy(loading = false)
		else -> state
	}

	override fun produceAction(command: Command) = when (command) {
		is ProduceActionCommand.ShowError -> MyAction.ShowError(command.message)
		else -> null
	}

	sealed class ProduceActionCommand : Command {
		data class ShowError(val message: String) : ProduceActionCommand()
	}
}
```
`MyFragment`:
```kotlin
class MyFragment : Fragment(), MviView<MyState, MyAction> {

	...

	override fun render(state: MyState) {
		my_progress.visibility = if (state.loading) View.VISIBLE else View.GONE
		...
	}

	override fun processAction(action: MyAction) {
		when (action) {
			is MyAction.ShowError -> Toast.makeText(requireContext(), action.message, Toast.LENGTH_SHORT).show()
		}
	}
}
```

In this case on `GetCountriesMiddleware.Output.Failed` we will update UI in both ways: by sending new Action and by updating State.

## About navigation
Does navigation relate to State? No, of course. Is this an Action? Yes. But most probably you don't want View know, what is navigation. If you used MVP, then you most probably called `Navigator`, `Router` or `Coordinator` (or something like this, that contains navigation logic) from Presenter. You can do it with a little trick in Store too. Moreover, `produceAction` will be executed on the `foregroundScheduler`.
`MyStore`:
```kotlin
class MyStore() : Store<MyEvent, Nothing, Nothing>(...) {

	...

	override fun produceAction(command: Command) = when (command) {
		is ProduceActionCommand.OpenFoo -> {
			router.openFoo()
			null
		}
		else -> null
	}

	sealed class ProduceActionCommand : Command {
		object OpenFoo : ProduceActionCommand()
	}

}
```