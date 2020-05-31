You can send events from View to Store in two ways:
```kotlin
fun dispatchEvent(event: Event)
```
```kotlin
fun dispatchEventSource(eventSource: Observable<Event>)
```

If you don't use [RxBinding](https://github.com/JakeWharton/RxBinding), you'll probably don't need the second way at all. 

Let's send button click event to our view (by both ways).

`fragment_my.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android = "http://schemas.android.com/apk/res/android"
	android:layout_width = "match_parent"
	android:layout_height = "match_parent"
	>

	<Button
		android:id = "@+id/my_button"
		android:layout_width = "wrap_content"
		android:layout_height = "wrap_content"
		android:layout_gravity = "center"
		/>

</FrameLayout>
```

`MyEvent`:
```kotlin
sealed class MyEvent {
	object MyButtonClicked : MyEvent()
}
```

`MyStore`:
```kotlin
import com.github.c5fr7q.jungle.Store
import io.reactivex.android.schedulers.AndroidSchedulers
import io.reactivex.schedulers.Schedulers

class MyStore : Store<MyEvent, Nothing, Nothing>(
	foregroundScheduler = AndroidSchedulers.mainThread(),
	backgroundScheduler = Schedulers.computation()
)
```

`MyFragment`(Kotlin's synthetics are used):
```kotlin
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import com.example.myapplication.R
import com.github.c5fr7q.jungle.MviView
import com.jakewharton.rxbinding2.view.RxView
import kotlinx.android.synthetic.main.fragment_my.*

class MyFragment : Fragment(), MviView<Nothing, Nothing> {

	lateinit var store: MyStore

	override fun onCreate(savedInstanceState: Bundle?) {
		super.onCreate(savedInstanceState)
		store = MyStore()
	}

	override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?) =
		inflater.inflate(R.layout.fragment_my, container, false)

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

	override fun onDestroyView() {
		super.onDestroyView()
		store.detach()
	}
}
```
Use the way you like more. Or just use both of them. 

It should also be noted, that all Events you send after `detach` will be ignored.