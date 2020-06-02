## Base
**What is a Middleware?** Middleware is a middleman between one functionality of business logic and UI. Roughly speaking, Store is a set of Middlewares.

**What should we do Store to understand, which Middleware logic should be processed?** First of all, we should transform our Event to Command, which relates only to our Middleware. This Command will be a start signal for the last one.

**What Middleware should actually do?**
1. Deal with your business logic. For example: 
<br>`GetCoolHatsInteractor.execute()` - nice;
<br>`AuthenticationRepository.login(userName, password)` - normal;
<br>`RandomPhotoApi.getRandomPhotos()` - please, don't do like that.
<br> That depends on what your architecture is.
2. Deal with different Android-specific Utils (processing keyboard state, requesting permissions e.t.c)

## Show me the code!!! ##

`GetCountriesMiddleware`:
```kotlin
import com.github.c5fr7q.jungle.command.Command
import com.github.c5fr7q.jungle.command.CommandResult
import com.github.c5fr7q.jungle.command.Middleware
import io.reactivex.Observable
import io.reactivex.ObservableSource

class GetCountriesMiddleware(
	private val getCountriesInteractor: GetCountriesInteractor
) : Middleware<GetCountriesMiddleware.Input>() {
	override val inputType = Input::class.java

	override fun transform(upstream: Observable<Input>): ObservableSource<CommandResult> {
		return upstream.switchMap {
			getCountriesInteractor.execute()
				.map<Output> { Output.Loaded(it) }
				.onErrorReturn { Output.Failed(it.message ?: "Can't load countries") }
				.startWith(Output.Loading)
		}
	}

	object Input : Command

	sealed class Output : CommandResult {
		object Loading : Output()
		data class Loaded(val countries: List<Country>) : Output()
		data class Failed(val error: String) : Output()
	}
}
```
`GetCountriesInteractor`:
```kotlin
import io.reactivex.Observable

interface GetCountriesInteractor {
	fun execute(): Observable<List<Country>>
}
```
`MyStore`:
```kotlin
class MyStore(
	getCountriesMiddleware: GetCountriesMiddleware
) : Store<MyEvent, Nothing, Nothing>(...) {
	override val middlewares = listOf(getCountriesMiddleware)

	override fun convertEvent(event: MyEvent) = when (event) {
		MyEvent.MyButtonClicked -> GetCountriesMiddleware.Input
	}
}
```
**What do we have here?** By sending `MyEvent.MyButtonClicked` we request some Countries. Result of that request will be returned as `Output`. According to that result we will further update our UI.

**What if i have more than one Middleware?** Put it to `middlewares`, process its Command.

**What if my request to business logic should contain some params?** You can pass them either directly through event, or through `StatefulMiddleware` (read about it below)

**What if my request to business logic doesn't return anything?** Well, you can use `doWithNothing` extension function, that is actually a combination of `doOnNext` and `map{CommandResult.Nothing}`. For instance:
```kotlin
override fun transform(upstream: Observable<Input>): ObservableSource<CommandResult> =
	upstream.doWithNothing {
		updatePhotoSettingsInteractor.execute(it.photoSettings)
	}

```
## BoostrapCommands
Sometimes you'll need to get some data and update your UI without any user interaction. For example, a View, that shows actual news on being opened. `bootstrapCommands` in `Store` are created exactly for that purpose. All you need to do is to override that field and list all the Commands, that should be performed on `Store.attach`.

Example:
```kotlin
override val bootstrapCommands = listOf(GetCountriesMiddleware.Input)
``` 

## StatefulMiddleware
If you didn't read [Producing States](https://github.com/C5FR7Q/Jungle/wiki/Producing-States) article yet, please do it first.

It's possible, that sometimes you'll need to pass some State's data to your business logic. Well, yeah, you can add all that data directly to Event, but it's dirty way. Don't do that. Never.

Most common case for described situation is authorization (registration). Imagine. Your UI has a lot of data user enters: login, password, email, phone number, several switches, several radio groups, several check box groups. So, by clicking "Register" button all that data should be send to your server. If you want to put that all into your `RegisterEvent.OnRegisterClicked`, you will get data from every UI component, what is bad. Almost every update of any UI component should also update State. So, you can get that data from the State.

To deal with such a case you should use `StatefulMiddleware`. Unlike `Middleware`, it provides not only Event, but also State too. You also should put it not into `middlewares`, but into `statefulMiddlewares` in your Store.

Example:

`DownloadMiddleware`:
```kotlin
import android.Manifest.permission.WRITE_EXTERNAL_STORAGE
import com.github.c5fr7q.jungle.command.Command
import com.github.c5fr7q.jungle.command.CommandResult
import com.github.c5fr7q.jungle.command.StatefulMiddleware
import io.reactivex.Observable
import io.reactivex.ObservableSource

class DownloadMiddleware(
	private val downloadPhotoInteractor: DownloadPhotoInteractor,
	private val permissionManager: PermissionManager
) : StatefulMiddleware<DownloadMiddleware.Input, MainItemState>() {
	override val inputType = Input::class.java

	override fun transform(upstream: Observable<CommandState>): ObservableSource<CommandResult> =
		upstream.switchMap { commandState ->
			permissionManager.requestPermission(WRITE_EXTERNAL_STORAGE)
				.filter { it }
				.switchMapSingle { downloadPhotoInteractor.execute(commandState.state.photo!!) }
		}
			.map { Output(it) }


	object Input : Command
	data class Output(val successful: Boolean) : CommandResult
}
```
`MyStore`:
```kotlin
override val statefulMiddlewares = listOf(downloadMiddleware)
```

## Produce new Command
If you want your Middleware's CommandResult to create new Command, you can simply override `produceCommand` in your Store. It can be useful if that result should start some Middleware processing, or when you want to pass Action to your View.