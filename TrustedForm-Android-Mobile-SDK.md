# TrustedForm Android Mobile SDK

The TrustedForm Android Mobile SDK enables developers to add the TrustedForm functionality to their Android apps.

---

# Quick start guide

Minimal Android SDK: 24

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

    implementation "ActiveProspect:sdk-dev:0.1.0"
```

## Configuring TrustedForm Mobile SDK
The TrustedForm Mobile SDK has to be initialized properly before you can use its functionalities. To configure the SDK use the `configure(appId, activityContext)` method:

```
TrustedForm.configure(BuildConfig.APPLICATION_ID, requireContext())
```

## Creating a certificate
After TrustedForm has been configured, we can request a TrustedForm Certificate which is needed to initialize a TrustedFormWidget. Certificate requires `consentText` that would be displayed with widget.

```
 val consentText = getString(R.string.checkable_terms_text)
 TrustedForm.createCertificate(consentText) { cert -> ... }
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
 TrustedForm.createCertificate(consentText) { cert ->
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
    private fun setupTrustedFrom() = with(binding) {
        textDemoEmail.isSensitive = true

        val consentText = getString(R.string.checkable_terms_text)
        TrustedForm.configure(BuildConfig.APPLICATION_ID, requireContext())

        widgetFormDemo.isCheckboxRequired = false
        widgetFormDemo.isSubmitEnabled = true

        TrustedForm.createCertificate(consentText) { certificate ->
            fragmentViewModel.setCertificate(certificate) 
            widgetFormDemo.initialize(certificate )
        }
    }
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

The consent checkbox visible in the `TrustedFormWidget` is visible by default. When consent checkbox is visible, the Submit button will appear in a disabled state, and the user will not be able to submit the form until they opt in by ticking the consent checkbox.

If active opt-in is not required from the user, you can hide the consent checkbox and prevent it from blocking the Submit button using `setCheckboxRequired(false)`.

### TrustedFormWidget.setOnConsentChangeListener Method

`TrustedFormWidget.setOnConsentChangeListener ` can be used to intercept opt-in and opt-out events (that happen after user checks/unchecks consent checkmark). Whenever a checkmark changes it state, `onConsentChangeListener` pushes `Boolean` update with current checkmark state

### TrustedFormWidget.setOnSubmitListener Method

`TrustedFormWidget.setOnSubmitListener ` can be used to intercept `submit` event. When widget submit button is pressed, `onSubmitListener` pushes `Unit` update that button was clicked

### TrustedFormWidget.setSubmitEnabled Method

`TrustedFormWidget.setSubmitEnabled` can be used to set the state of the Submit button to active/ disabled.

## TrustedFormWidget Events

The TrustedFormWidget automatically records the following user interactions and documents them on the `Certificate`:

| Event | Description |
|--|--|
| opt-in | Recorded every time the consent checkbox is checked. |
| opt-out | Recorded every time the consent checkbox is unchecked. |
| form-submitted | Recorded when the form is submitted. |

---

# TrustedForm Class

TrustedForm Mobile SDK provides a `TrustedForm` class, with additional methods to document the user's interaction with the form.

## TrustedForm Methods

| Method | Description |
|--|--|
| [configure](#trustedforminterface.configure-method) | Initialize dependencies and application id used by the library |
| [createCertificate](#trustedforminterface.createcertificate-method) | Create a `Certificate` required to initialize the `TrustedFormWidget`. |
| [addScreenshotTo](#trustedforminterface.addscreenshotto-method)| Take a screenshot of the user's viewport and attach it to a `Certificate`. |

### TrustedForm.configure Method

`TrustedForm` provides the `configure` method, which is used to complete the initial configuration of the SDK.

### TrustedForm.createCertificate Method

`TrustedForm` provides the `createCertificate` method, which can be used to create a `Certificate`. A `Certificate` is required to initialize the `TrustedFormWidget`.

### TrustedForm.addScreenshotTo Method

`TrustedForm` provides the `addScreenshotTo` method, which takes a screenshot current visible view,  and attaches it the `Certificate`.

Screenshots will be removed from the user’s device after they have been sent over the API.