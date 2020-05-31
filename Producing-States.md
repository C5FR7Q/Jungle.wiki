Well, let's say we already have a `MyStore`, that contains `GetCountriesMiddleware`, that returns the next CommandResult:
```kotlin
sealed class Output : CommandResult {
	object Loading : Output()
	data class Loaded(val countries: List<Country>) : Output()
	data class Failed(val error: String) : Output()
}
```

Now we want to show ProgressBar if Countries are loading, list of data - otherwise (if have no error). Remember, our View updates either by Action, or by State update. All you need to update current State is to override `initialState` and `reduceCommandResult` in `MyStore`. When reducing CommandResult, you should change **only** that parameters of state, you suppose should be changed. Let's do it and render that State in our View.

`MyState`:
```kotlin
data class MyState(
	val loading: Boolean = false,
	val countries: List<Country> = emptyList()
)
```
`MyStore`:
```kotlin

class MyStore(...) : Store<MyEvent, MyState, Nothing>(...) {
	override val initialState = MyState()

	...

	override fun reduceCommandResult(state: MyState, commandResult: CommandResult) = when (commandResult) {
		is GetCountriesMiddleware.Output.Loading -> state.copy(loading = true)
		is GetCountriesMiddleware.Output.Loaded -> state.copy(loading = false, countries = commandResult.countries)
		is GetCountriesMiddleware.Output.Failed -> state.copy(loading = false)
		else -> state
	}
}
```
`MyFragment`:
```kotlin
class MyFragment : Fragment(), MviView<MyState, Nothing> {

	...

	override fun render(state: MyState) {
		my_progress.visibility = if (state.loading) View.VISIBLE else View.GONE
		my_recycler.visibility = if (state.countries.isNotEmpty()) View.VISIBLE else View.GONE
		(my_recycler.adapter as? MyAdapter)?.let { adapter ->
			adapter.setItems(state.countries.map { DemoAdapter.DemoModel(it.name) })
			adapter.notifyDataSetChanged()
		}
	}
}
```

So, our state contains info about loading state and about items, that View should display. Remember the cases with device rotation, with `onSaveInstanceState` and all that bullshit magic? You have now no such a problem at all, because the last state will be rendered on view being recreated.

## CommandCommandResult
A State should be updated in two cases:
1. When your business logic requires of that;
2. When your user interacts with UI components so that UI changes (For example: enters data into EditText, selects CheckBox or RadioButton e.t.c.)

In the second case you might don't want to pass that updates to your business logic right now. For example, you don't want to send login or password from its fields before user clicked appropriate button. All you need to do is to save that changes to your State. All that data can later be used with `StatefulMiddleware`. Let's look at the example:

`MyState`:
```kotlin
data class MyState(
	val text: String = ""
)
```
`MyStore`:
```kotlin
class MyStore() : Store<MyEvent, MyState, Nothing>(...) {
	override val initialState = MyState()

	override fun convertEvent(event: MyEvent) = when (event) {
		is MyEvent.MyTextChanged -> UiUpdate.TextChanged(event.text)
	}

	override fun reduceCommandResult(state: MyState, commandResult: CommandResult) = when (commandResult) {
		is UiUpdate.TextChanged -> state.copy(text = commandResult.text)
		else -> state
	}

	sealed class UiUpdate : CommandCommandResult {
		data class TextChanged(val text: String) : UiUpdate()
	}
}
```
`MyFragment`:
```kotlin
class MyFragment : Fragment(), MviView<MyState, Nothing> {

	...

	override fun render(state: MyState) {
		if (my_text.text != state.text) {
			my_text.text = state.text
		}
	}
}
```

**NOTE:** in our `render` we check view's text first, and only if it differs from state's one, we change it. This is necessary to prevent infinite loops.