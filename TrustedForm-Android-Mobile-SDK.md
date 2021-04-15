# TrustedForm Android Mobile SDK

The TrustedForm Android Mobile SDK enables developers to add the TrustedForm functionality to their Android apps.

---

# Quick start guide

Minimal SDK: 21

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

### Declare library dependency in app `build.gradle`:
```
dependencies {

    implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion"
    ...

    implementation "active-prospect:trusted-form:0.2.4"
```

## Configuring TrustedForm Mobile SDK
The TrustedForm Mobile SDK has to be initialized properly before you can use its functionalities. To configure the SDK use the `configure(appId, authToken, application)` method:

```
TrustedForm.configure(BuildConfig.APPLICATION_ID, authenticationToken, application)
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


// Dispatching touch events is needed for Automatic Events Tracking

class ExampleMainActivity() : Activity() {

    override fun dispatchTouchEvent(ev: MotionEvent): Boolean {
        TrustedForm.default.onTouchEvent(ev)
        return super.dispatchTouchEvent(ev)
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
| [initialize](#trustedformwidget.initialize-method) | Initialize widget with Trusted certificate |
| [isCheckboxOn](#trustedformwidget.setcheckboxrequired-method) | Stores current state of checkbox (enabled/disabled) |
| [isCheckboxRequired](#trustedformwidget.setcheckboxrequired-method) | Display/ hide the optional consent checkbox in the widget. |
| [isSubmitEnabled](#trustedformwidget.setsubmitenabled-method) | Enable/ disable the Submit button in the widget. |
| [setOnConsentChangeListener](#trustedformwidget.setonconsentchangelistener-method) | Callback that will notify developer of current checkbox state |
| [setOnSubmitListener](#trustedformwidget.setonsubmitlistener-method) | Callback that will notify developer of when submit button was clicked |


### TrustedFormWidget.initialize Method

`TrustedFormWidget.initialize` is used to assign a certificate object to TrustedFormWidget. Consent Text that is shown on widget is stored in Certificate object.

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

## Automatic tracking of interaction events

TrustedForm Mobile SDK tracks user activity on a displayed form. We identify following user actions:

| User Action | Parameters Logged |
|--|--|
| [tap](#trustedform.tap)| `x` position, `y` position, tapped controls `id` |
| [focus](#trustedform.focus)| focused controls `id`|
| [input changed](#trustedform.input-changed) | `id` of the control, new `value` |

### trustedform.tap

After user taps on a view, an event is send with view's id and fingers `x,y` position on screen.

### trustedform.focus

After focus is switched to a different control, an event is send with view `id`.

### trustedform.input-changed

When user edits control's content, e.g. text field input - an event is sent with control's `id` and new value.

### Additional events
| Event | Details |
|--|--|
| `Consent visible` | recorder when consent language becomes visible to the user |
| `Consent hidden` | recorded when consent language disappears from the users view |
---

# Configuring TrustedForm events tracking
TrustedForm Mobile SDK attempts to track user gestures, but to enable it host app has to dispatch touch events to TrustedForm. It can be done as shown below

```
class MainActivity() : Activity() {

   [...]

    override fun dispatchTouchEvent(ev: MotionEvent): Boolean {

        TrustedForm.default.onTouchEvent(ev)
        return super.dispatchTouchEvent(ev)
    }

```

After setting up touch events dispatching to TrustedForm, you'll need to initiate tracking and specify a Certificate that the events should be tracked for. We've provided a `startTracking` and `stopTracking` methods for this purpose. `startTracking` is meant to be invoked when a form is presented to the user and `stopTracking` should be invoked after user's interaction with the form is finished and it's no longer visible.

Here's an example of tracking setup:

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

![TrustedFormWidgetAnatomy.png](https://user-images.githubusercontent.com/79461692/114863390-f5b5a980-9def-11eb-9267-c5c73da0c9ad.png)

1. Consent Background
2. Consent Checkbox
3. Consent Text
4. Trusted Form Help
5. Submit Button
6. Submit Button Text
# Customizing the widget
We've provided 2 ways in which you can customize your widget: 
 * using XML attributes 
 * class parameters.

## 3.1 Trusted Form Widget XML Customization
Mobile SDK allows developer to use XML attributes for changing colors of widget view.

Below you can find an example of fully customized widget:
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

## 3.2 Trusted Form Widget Customization
Another way to customize widget is to use widget class properties in code.

```         
            widget.buttonBackgroundColor = Color.BLACK
            widget.buttonTextColor = Color.WHITE
            widget.consentBorderColor = Color.GRAY
            widget.consentBackgroundColor = Color.BLACK
            widget.consentTextColor = Color.BLACK
```

# 4. Limitations
In order to prevent un-readable text and low contrast color compositions library tries to sanitize provided custom colors by calculating contrast difference between them. They are checked within two separate groups:
1. Consent text color and consent background color
2. "Submit" button text color and "Submit" button background color

Contrast ratio greater than <b>4.0</b> is required. If it's lower than that widget falls back to default colors.
You can check contrast ratio between two colors using this page: https://contrast-ratio.com.

---

## Customizable attributes

| Method | Description |
|--|--|
| [consentBackgroundColor](#trustedformwidget.consentBackgroundColor-method) | Changes color of consent background |
| [consentTextColor](#trustedformwidget.consentTextColor-method) | Changes color of consent text |
| [consentBorderColor](#trustedformwidget.consentBorderColor-method) | Changes color of consent border |
| [submitButtonColor](#trustedformwidget.submitButtonColor-method) | Changes color of widget's button |
| [submitButtonDisabledColor](#trustedformwidget.submitButtonDisabledColor-method) | Changes disabled state color of widget's button |
| [submitButtonTextColor](#trustedformwidget.submitButtonTextColor-method) | Changes color of widget's button text |
| [submitButtonText](#trustedformwidget.submitButtonText-method) | Changes text displayed on widget's button |

#### TrustedFormWidget.consentBackgroundColor

`TrustedFormWidget.consentBackgroundColor` is used to change consent background color.

#### TrustedFormWidget.consentTextColor

`TrustedFormWidget.consentTextColor` is used to change consent text color.

#### TrustedFormWidget.consentBorderColor

`TrustedFormWidget.consentBorderColor` is used to change consent border color.

#### TrustedFormWidget.submitButtonColor

`TrustedFormWidget.submitButtonColor` is used to change color of widget submit button.

#### TrustedFormWidget.submitButtonDisabledColor

`TrustedFormWidget.submitButtonDisabledColor` is used to change color of disabled widget submit button.

#### TrustedFormWidget.submitButtonTextColor

`TrustedFormWidget.submitButtonTextColor` is used to change color of "Submit" button label.

#### TrustedFormWidget.submitButtonText

`TrustedFormWidget.submitButtonText` is used to change text of "Submit" button.