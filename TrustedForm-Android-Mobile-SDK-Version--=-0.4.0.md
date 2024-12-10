# TrustedForm Android Mobile SDK

The TrustedForm Android Mobile SDK enables developers to add the TrustedForm functionality to their Android apps.

---

# Quick start guide

- Minimal SDK(TrustedForm): 21

- Minimal SDK(TrustedForm Compose): 24


## Adding the SDK to an Android project
### GitHub Package Registry
SDK package is currently hosted on GitHub Package Registry - to be able to access it through Android Studio/gradle a Personal Access Token may be required. Below you'll find basic steps to generate it and use it in your gradle configuration.
SDK distribution method may change in future releases.

### Generate a Personal Access Token for GitHub
Navigate to `Personal access tokens` page on GitHub:
`Settings -> Developer Settings -> Personal Access Tokens -> Generate new token`
Make sure to select the `("read:packages")` scope and click "Generate token".

### Update build.gradle inside the application module
Add the following code to build.gradle inside your application module:
```
  repositories {
        google()
        jcenter()
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/activeprospect/trustedform-android-sdk")
            
             credentials {
                username = GITHUB_USERNAME
                password = GITHUB_ACCESS_TOKEN
            }

        }
    }
   dependencies {
        classpath "com.github.dcendents:android-maven-gradle-plugin:2.1"
    }
```

### Declare Traditional Android UI Toolkit (XML Based Views) library dependency in app `build.gradle`:
```
dependencies {

    implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion"
    ...

    implementation "active-prospect:trusted-form:$latestTrustedFormVersion"
}
```

### Declare Jetpack Compose library dependency in app `build.gradle`. Ensure that dataBinding and compose are both enabled:
```
android {
    buildFeatures {
        compose true
        dataBinding true
    }
}

dependencies {

    implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion"
    ...

    implementation "active-prospect:trusted-form-compose:$latestTrustedFormVersion"
}
```

## Configuring TrustedForm Mobile SDK
The TrustedForm Mobile SDK has to be initialized properly before you can use its functionalities. 

### trusted-form Version >= 0.4.0 || trusted-form-compose Version >= 0.2.20
To configure the SDK use the `configure(appId, apiUrl, certUrl, accessToken, application)` method:
```
TrustedForm.configure(
            appId = BuildConfig.APPLICATION_ID,
            apiUrl = BuildConfig.TRUSTED_FORM_URL,
            certUrl = BuildConfig.CERTIFICATE_URL,
            accessToken = BuildConfig.API_TOKEN,
            application = this
        )
```

### trusted-form Version <= 0.3.1
To configure the SDK use the `configure(appId, accessToken, application)` method:
```
TrustedForm.configure(BuildConfig.APPLICATION_ID, accessToken, application)
```

## Creating a certificate
After TrustedForm has been configured, we can request a TrustedForm Certificate which is needed to initialize a TrustedFormWidget. Certificate requires `consentText` that would be displayed with widget.

```
 val consentText = getString(R.string.checkable_terms_text)
 TrustedForm.default.createCertificate(consentText) { cert -> ... }
```

## Initializing TrustedFormWidget
Library provides a TrustedFormWidget view that may be implemented in layout resources. TrustedFormWidget has to be initialized with a Certificate to be fully functional. After obtaining the Certificate object from `createCertificate(..)` method, you can assign that Certificate to custom view.

You can find the XML view declaration below:
```
 <com.activeprospect.trustedform.sdk.api.view.TrustedFormWidget
            android:id="@+id/widgetFormDemo"
            android:layout_width="0dp"
            android:layout_height="wrap_content" />
```

Assign the Certificate to it as shown:
```
 TrustedForm.default.createCertificate(consentText) { cert ->
            widgetFormDemo.initialize(cert)
        }
```

For Jetpack Compose, ensure that app parent theme inherits from Material Components in your themes.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.ClientApplicationTheme" parent="Theme.MaterialComponents.Bridge" />
</resources>
```

You can find the compose view declaration and how assign the Certificate below:
```
   TrustedFormWidget(
        modifier = Modifier.fillMaxSize(),
        onConsentChange = { consentGiven -> //TODO: Implement consent change },
        onSubmit =  { //TODO: Implement submit click },
        certificate = viewModel.cerificate,
        isSubmitEnabled = isLoaded,
        [...]
   )
```

## Specifying sensitive fields
If a field in the form may contain sensitive data, you can use `isSensitive` view extension provided by the library. That will notify the SDK to censor the content of the field on screenshots taken by the TrustedForm Mobile SDK.

Example usage:
```
textDemoPhone.isSensitive = false
```

## Full setup example

The below example shows how to fully set up TrustedForm Android SDK for use:
```
class ExampleApplicationApplication(): Application

    override fun onCreate() {
        super.onCreate()
        TrustedForm.configure(BuildConfig.APPLICATION_ID, authenticationToken, application)
    }

  [...]

class ExampleFragment() : Fragment() {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        setupTrustedForm()
    }

    private fun setupTrustedFrom() {
        val consentText = getString(R.string.checkable_terms_text

        TrustedForm.default.createCertificate(consentText) { cert ->
            trustedFormWidget.initialize(cert)
            TrustedForm.default.startTracking(cert, requireActivity())
        }
    }

    override fun onDestroyView() {
        TrustedForm.default.stopTracking(cert, requireActivity())
        super.onDestroyView()
    }

  [...]
```

---

# TrustedFormWidget Class

The `TrustedFormWidget` class represents a self-contained view that can be included on a form in your native app.

## TrustedFormWidget UI elements

When added to the form, `TrustedFormWidget` view will contain the following UI elements:
* Consent language - the consent text displayed to the user viewing the form
* Consent checkbox (optional) - used to capture active opt-in from the user
* Submit button - used to submit the form
* TrustedForm icon - displays a tooltip with additional information about TrustedForm to the user

## Taking screenshots with the TrustedFormWidget
Once integrated with the form, `TrustedFormWidget` will automatically take screenshots of some of the user’s interactions with the form, and attach them to the `Certificate`.

Screenshots are taken automatically:
* When the user has entered the form
* When the user has ticked the consent checkbox
* When the user has unticked the consent checkbox
* When the user has pressed the submit button

## TrustedFormWidget Methods

| Method | Description |
|--|--|
| [initialize](#trustedformwidget.initialize-method) | Initialize widget with Trusted certificate. In the compose widget, the initialization happens within the Composable provided. |
| [isCheckboxOn](#trustedformwidget.setcheckboxrequired-method) | Stores current state of checkbox (enabled/disabled) |
| [isCheckboxRequired](#trustedformwidget.setcheckboxrequired-method) | Display/ hide the optional consent checkbox in the widget. |
| [isSubmitEnabled](#trustedformwidget.setsubmitenabled-method) | Enable/ disable the Submit button in the widget. |
| [setOnConsentChangeListener](#trustedformwidget.setonconsentchangelistener-method) | Callback that will notify developer of current checkbox state |
| [setOnSubmitListener](#trustedformwidget.setonsubmitlistener-method) | Callback that will notify developer of when submit button was clicked |


### TrustedFormWidget.initialize Method

`TrustedFormWidget.initialize` is used to assign a certificate object to TrustedFormWidget. Consent Text that is shown on widget is stored in Certificate object. If the Composable TrustedFormWidget is used, the certificate passed to the widget will automatically initialize the widget with the appropriate Consent Text.

### TrustedFormWidget.setCheckboxRequired Method

`TrustedFormWidget.setCheckboxRequired` can be used to display/hide the optional consent checkbox.

The consent checkbox embedded in the `TrustedFormWidget` is visible by default. When consent checkbox is visible, the Submit button will appear in a disabled state, and the user will not be able to submit the form until they opt in by ticking the consent checkbox.

If explicit opt-in is not required from the user, you can hide the consent checkbox and prevent it from blocking the Submit button setting `isCheckboxRequired` to `false`.

### TrustedFormWidget.setOnConsentChangeListener Method

`TrustedFormWidget.setOnConsentChangeListener ` can be used to intercept opt-in and opt-out events (that happen after user checks/unchecks consent checkmark). Whenever a checkmark changes it state, `onConsentChangeListener` pushes `Boolean` update with current checkmark state

### TrustedFormWidget.setOnSubmitListener Method

`TrustedFormWidget.setOnSubmitListener ` can be used to intercept `submit` event. When widget submit button is pressed, `onSubmitListener` pushes `Unit` update that button was clicked

### TrustedFormWidget.setSubmitEnabled Method

`TrustedFormWidget.setSubmitEnabled` can be used to set the state of the Submit button to active/ disabled.

## TrustedFormWidget Events

The TrustedFormWidget automatically records the following user interactions and documents them in the `Certificate`:

| Event | Description |
|--|--|
| opt-in | Recorded every time the consent checkbox is checked. |
| opt-out | Recorded every time the consent checkbox is unchecked. |
| form-submitted | Recorded when the form is submitted. |

---

# Automatic tracking of interaction events

TrustedForm Mobile SDK tracks user activity on a selected form. We identify following user actions:

| User Action | Parameters Logged |
|--|--|
| [tap](#%22tap%22-event)| `x` position, `y` position, tapped control's `id` |
| [focus](#%22focus%22-event)| focused control's `id`|
| [input changed](#%22input-changed%22-event) | `id` of the control, new `value` |

### "tap" event

After user taps on an interactive view, e.g. a button - an event is sent with view's `id` and touch `x,y` position on screen.

### "focus" event

After focus is switched to a different control, an event is sent with view's `id`.

### "input-changed" event

When user edits control's content, e.g. text field input - an event is sent with control's `id` and the new value.

### Additional events
| Event | Details |
|--|--|
| `Consent visible` | recorded when consent language becomes visible to the user |
| `Consent hidden` | recorded when consent language disappears from the users view |


## Configuring TrustedForm events tracking
To enable tracking you'll need to specify a `Certificate` that the events should be tracked for. We've provided the `startTracking` method for this purpose. `startTracking` is meant to be invoked when a form is presented to the user. To disable tracking `stopTracking` method should be invoked, usually after user's interaction with the form is finished and it's no longer visible.

Here's an example of a basic tracking setup:

```
class ExampleFragment() : Fragment() {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        setupTrustedForm()
    }

    private fun setupTrustedFrom() {
        val consentText = getString(R.string.checkable_terms_text

        TrustedForm.default.createCertificate(consentText) { cert ->
            trustedFormWidget.initialize(cert)
            TrustedForm.default.startTracking(cert, requireActivity())
        }
    }

    override fun onDestroyView() {
        TrustedForm.default.stopTracking(cert, requireActivity())
        super.onDestroyView()
    }

```

---

# TrustedForm Class

TrustedForm Mobile SDK provides a `TrustedForm` class, with additional methods to document the user's interaction with the form.

## TrustedForm Methods

| Method | Description |
|--|--|
| [configure](#trustedforminterface.configure-method) | Initialize dependencies, access token and application id used by the library |
| [createCertificate](#trustedforminterface.createcertificate-method) | Create a `Certificate` required to initialize the `TrustedFormWidget`. |
| [addScreenshotTo](#trustedforminterface.addscreenshotto-method)| Take a screenshot of the user's viewport and attach it to a `Certificate`. |

### TrustedForm.configure Method

`TrustedForm` provides the `configure` method, which is used to complete the initial configuration of the SDK.

### TrustedForm.createCertificate Method

`TrustedForm` provides the `createCertificate` method, which can be used to create a `Certificate`. A `Certificate` is required to initialize the `TrustedFormWidget`.

### TrustedForm.addScreenshotTo Method

`TrustedForm` provides the `addScreenshotTo` method, which takes a screenshot current visible view,  and attaches it the `Certificate`.

Screenshots will be removed from the user’s device after they have been sent over the API.

---

# Android Trusted Widget Customization 

## Trusted Form Widget Anatomy

![TrustedFormWidgetAnatomy](https://user-images.githubusercontent.com/79461692/138515117-f1376bd2-3408-4545-afdf-5fd062be677b.png)

1. Consent Background
2. Consent Checkbox
3. Consent Text
5. Submit Button
6. Submit Button Text

# Customizing the widget
We've provided 2 ways in which you can customize your widget: 
 * using XML attributes 
 * class parameters.

## Trusted Form Widget XML Customization
Mobile SDK allows developer to use XML attributes for changing colors of widget view.

Below you can find an example of a customized widget:
```
   <com.activeprospect.trustedform.sdk.api.view.TrustedFormWidget
            android:id="@+id/widgetFormDemo"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            consentBackgroundColor="@{@color/secondary}"
            consentTextColor="@{@color/white}"
            consentBorderColor=@{@color/gray}
            submitButtonColor="@{@color/primary}"
            submitButtonText="@{@string/submit}"
            submitButtonTextColor="@{@color/white}" />
```

## Trusted Form Widget Customization
Another way to customize widget is to use widget class properties in code.

```         
            widget.buttonBackgroundColor = Color.BLACK
            widget.buttonTextColor = Color.WHITE
            widget.consentBorderColor = Color.GRAY
            widget.consentBackgroundColor = Color.BLACK
            widget.consentTextColor = Color.BLACK
```

## Jetpack Compose Trusted Form Widget Customization
In order to customize the Composable TrustedFormWidget call the customization parameters within the initialization of the composable.

```         
    TrustedFormWidget(
        modifier = Modifier.fillMaxSize(),
        onConsentChange = { consentGiven -> //TODO: Implement consent change },
        onSubmit =  { //TODO: Implement submit click },
        certificate = viewModel.cerificate,
        isSubmitEnabled = isLoaded,
        submitButtonColor = Color.Red.toArgb(),
        submitButtonTextColor = Color.Black.toArgb(),
        consentBorderColor = Color.Blue.toArgb(),
        consentBackgroundColor = Color.DarkGray.toArgb(),
        consentTextColor = Color.Green.toArgb()
  )
```

## Customizable attributes

| XML Attribute Name | Format | Field or Function Name | Description |
|--|--|--|--|
| `submitButtonTextAppearance` | reference | `setSubmitButtonTextAppearance(@StyleRes resId: Int)` | Reference to another styleable resource with text appearance attributes for a submit button. |
| `submitButtonCornerRadius` | dimension | `setSubmitButtonCornerRadius(@Px radius: Int)` | Radius of submit button’s background rounded corners |
| `submitButtonHeight` | dimension | `setSubmitButtonHeight(@Px height: Int)` | Height of the submit button |
| `submitButtonColor` | color | `submitButtonColor: Int` | Color of submit button’s background in enabled state |
| `submitButtonDisabledColor` | color | `submitButtonDisabledColor: Int ` | Color of submit button’s background in disabled state |
| `submitButtonTextColor` | color | `submitButtonTextColor: Int` | Color of submit button’s text |
| `submitButtonText` | string | `submitButtonText: String` | Text used as submit button’s label |
| `consentTextAppearance` | reference | `setConsentTextAppearance(@StyleRes resId: Int)` | Reference to another styleable resource with text appearance attributes of a consent text. |
| `consentTextColor` | color | `consentTextColor: Int` | Color of the consent’s text |
| `consentPosition` | enum (top, bottom) | `setConsentPosition(position: Position)` | Position of a card with consent text relative to submit button |
| `isConsentBorderVisible` | boolean | `isConsentBorderVisible: Boolean ` | Determines whether or not a border around the consent text is visible |
| `consentBorderColor` | color | `consentBorderColor: Int` | Color of the border around consent text |
| `consentBackgroundColor` | color | `consentBackgroundColor: Int` | Color of a background under consent text |
| `isCheckboxRequired` | boolean | `isCheckboxRequired: Boolean` | Determines if a checkbox next to consent text is required to be checked and if it’s visible |

## Limitations
In order to prevent un-readable text and low contrast color compositions library tries to sanitize provided custom colors by calculating contrast difference between them. They are checked within two separate groups:
1. Consent text color and consent background color
2. "Submit" button text color and "Submit" button background color

Contrast ratio greater than <b>4.0</b> is required. If it's lower than that widget falls back to default colors.
You can check contrast ratio between two colors using this page: https://contrast-ratio.com.

---