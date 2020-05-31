You can send events from View to Store in two ways:
```kotlin
fun dispatchEvent(event: Event)
```
```kotlin
fun dispatchEventSource(eventSource: Observable<Event>)
```

If you don't use [RxBinding](https://github.com/JakeWharton/RxBinding), you'll probably don't need the second way at all. 

Let's send button click event to our view (by both ways).

`MyEvent`:
```kotlin
sealed class MyEvent {
	object MyButtonClicked : MyEvent()
}
```

`MyStore`:
```kotlin
class MyStore : Store<MyEvent, Nothing, Nothing>(...)
```

`MyFragment`(Kotlin's synthetics are used):
```kotlin
import com.jakewharton.rxbinding2.view.RxView
import kotlinx.android.synthetic.main.fragment_my.*

class MyFragment : Fragment(), MviView<Nothing, Nothing> {

	...

	override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
		super.onViewCreated(view, savedInstanceState)
		store.attach(view = this)

//		Dispatching event directly through the listener:
		my_button.setOnClickListener {
			store.dispatchEvent(MyEvent.MyButtonClicked)
		}

//		Dispatching event through RxBinding:
		store.dispatchEventSource(RxView.clicks(my_button).map { MyEvent.MyButtonClicked })
	}
}
```
Use the way you like more. Or just use both of them. 

It should also be noted, that all Events you send after `detach` will be ignored.