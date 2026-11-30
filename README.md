# AppeliumTests Android SDK

AppeliumTests [records your Android UI tests](https://www.appelium.com/ui-tests-recording) for [Appelium](https://www.appelium.com/), the mobile app quality platform hosted in Switzerland: a video of every test, its console and network logs with Logcat, and a screenshot at each failure. Appelium groups similar failures across runs and detects flaky tests. It works with instrumented tests that run with JUnit 4 and `AndroidJUnitRunner`, such as Espresso, UI Automator and Compose UI tests.

## Installation

The SDK is on [Maven Central](https://central.sonatype.com/artifact/com.appelium/appelium-tests), which Android projects include by default. Add its latest version to the **instrumented tests** of your app module, not to the app:

```gradle
androidTestImplementation("com.appelium:appelium-tests:<appelium-tests-version>")
```

The [integration guide](https://developer.appelium.com/documentation/tests/android/integration/) also covers the requirements and apps that use Firebase.

## Start the SDK

Instrumented tests have no `Application.onCreate`, so the SDK starts in a base class of your tests, with `AppeliumTestWatcher` as a JUnit rule that records each test:

```kotlin
import com.appelium.appelium_tests.AppeliumTestWatcher
import com.appelium.appelium_tests.AppeliumTests
import org.junit.Rule

open class BaseTest {

    @get:Rule
    val appeliumTestWatcher = AppeliumTestWatcher()

    init {
        AppeliumTests.Builder(apiKey = "YOUR_API_KEY").build()
    }

}
```

Then let your test classes extend `BaseTest`. You find the API key in the settings of your application in the [Dashboard](https://dashboard.appelium.com/settings/applications). UI test recording is part of the [PRO and ENTERPRISE plans](https://www.appelium.com/pricing).

## Documentation

The [developer portal](https://developer.appelium.com/documentation/tests/android/integration/) describes the options, test plan names, tests on several devices or with Test Orchestrator, [console logs](https://developer.appelium.com/documentation/tests/android/console-logs/) and [network logs](https://developer.appelium.com/documentation/tests/android/network-logs/). The [release notes](https://developer.appelium.com/release-notes/) list what each version adds.

To see the console logs, network logs and crashes of the app in each test report, also add [AppeliumFeedback for Android](https://github.com/Appelium/AppeliumFeedback-Android) to the app. For iOS UI tests, see [AppeliumTests for iOS](https://github.com/Appelium/AppeliumTests) and its [integration guide](https://developer.appelium.com/documentation/tests/ios/integration/).
