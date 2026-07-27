# TrustedForm Certify Mobile SDK - Quick Start Guide

The TrustedForm Certify Mobile SDK is designed to provide documentation of lead generation events that can be used to show evidence of prior express written consent given by consumers who desire to receive marketing communications. Following the instructions below will create a TrustedForm certificate that can be retained for your own records and/or distributed to lead buyers. The example code provided is a template to help you get started. It should be adapted to align with the specific requirements for your business and setup of your mobile application.

The Android version supports Jetpack Compose, offering seamless integration for lead publishers to certify leads generated from their mobile applications. React Native apps are supported through a thin native bridge over the same SDK — see [React Native Integration](#react-native-integration).

After you have created certificates, use TrustedForm Retain to access and store it in your ActiveProspect account.

---

## Installation

### 1. GitHub Package Registry Setup

Add the GitHub Package Registry to your project's root `build.gradle` (for React Native, this is `android/build.gradle`):

```groovy
allprojects {
    repositories {
        // ... other repositories
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/activeprospect/trustedform-android-sdk")
            credentials {
                username = project.findProperty("GITHUB_USERNAME") ?: System.getenv("GITHUB_USERNAME")
                password = project.findProperty("GITHUB_TOKEN") ?: System.getenv("GITHUB_TOKEN")
            }
        }
    }
}
```

### 2. Generate a Personal Access Token
1. Go to GitHub Settings → Developer Settings → Personal Access Tokens.
2. Generate a new token with read:packages scope.
3. Save the token securely.

### 3. Add the SDK Dependency

Update your app's build.gradle to include the TrustedForm SDK dependency:

```groovy
dependencies {
    implementation "active-prospect:trusted-form:0.6.0"
}
```

> **Version requirement.** The Jetpack Compose integration works from 0.5.0. The native-view API
> (`View.setTrustedFormRole`, `View.isSensitive`) that the [React Native Integration](#react-native-integration)
> section is built on, along with `submitForm` and `trackToggleInput`, was added in **0.6.0**.
> On 0.5.0 those symbols do not exist and the React Native examples will not compile.

**React Native apps** (`android/app/build.gradle`) also need:

```groovy
android {
    defaultConfig {
        minSdkVersion 26   // SDK minimum
    }
}

dependencies {
    implementation "active-prospect:trusted-form:0.6.0"
    // The SDK POM lists Compose artifacts without explicit versions
    implementation platform("androidx.compose:compose-bom:2023.10.00")
    implementation "androidx.appcompat:appcompat:1.4.1"
}
```

---

## Complete Implementation Flow

### Overview of the TrustedForm Process

The TrustedForm SDK follows a specific flow to ensure proper lead certification:

1. **Configuration** → 2. **Certificate Creation** → 3. **Tracking Setup** → 4. **Form Interaction** → 5. **Screenshot Capture** → 6. **Cleanup**

### Step-by-Step Requirements

#### Step 1: Configuration (Required)
- **When**: Application startup
- **Where**: Application class `onCreate()`
- **Requirements**: Valid app ID, API URLs, access token, Application context
- **Result**: SDK is ready for use

#### Step 2: Certificate Creation (Required)
- **When**: Before starting any form tracking
- **Where**: Activity/Fragment before displaying form
- **Requirements**: Valid configuration, network connectivity, valid access token
- **Result**: Certificate object for tracking

#### Step 3: Tracking Setup (Required)
- **When**: After successful certificate creation
- **Where**: Activity/Fragment after certificate creation
- **Requirements**: Valid certificate, valid Activity context, view hierarchy
- **Result**: Tracking is active and ready

#### Step 4: Form Interaction (Automatic)
- **When**: User interacts with form elements
- **Where**: Anywhere in the tracked Activity
- **Requirements**: Tracking must be active, elements must have proper roles
- **Result**: User interactions are tracked and recorded

#### Step 5: Screenshot Capture (Automatic + Manual)
- **When**: During form interactions and on demand
- **Where**: Throughout the tracked Activity
- **Requirements**: Tracking active, valid view hierarchy, sufficient storage
- **Result**: Screenshots captured and uploaded

#### Step 6: Cleanup (Required)
- **When**: Form submission or Activity/Fragment destruction
- **Where**: `onDestroy()` or `onDestroyView()`
- **Requirements**: Valid certificate reference
- **Result**: Resources cleaned up, tracking stopped

---

## Implementation

### 1. Initialize the SDK

Create an Application class and configure TrustedForm:

```kotlin
class YourApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        TrustedForm.configure(
            appId = "your-app-id",
            apiUrl = "https://api.trustedform.com",
            certUrl = "https://cert.trustedform.com",
            accessToken = "your-access-token",
            application = this
        )
    }
}
```

**Don't forget to register your Application class in your AndroidManifest.xml:**

```xml
<application
    android:name=".YourApplication"
    ... >
    <!-- your activities -->
</application>
```

#### Configuration Requirements

**Required Parameters:**
- `appId`: Your unique application identifier
- `apiUrl`: TrustedForm API endpoint (typically "https://api.trustedform.com")
- `certUrl`: TrustedForm certificate endpoint (typically "https://cert.trustedform.com")
- `accessToken`: Your ActiveProspect API access token
- `application`: Android Application instance

**Important Notes:**
- Configuration must be called before any other TrustedForm operations
- The SDK will throw `TrustedFormNotConfiguredException` if accessed before configuration
- Configuration is typically done once in your Application class
- All parameters are required and must be valid for the SDK to function properly
- **React Native**: configure from JS instead, via the bridge module (see [React Native Integration](#react-native-integration))

### 2. Create and Track Certificates

Create a TrustedForm certificate and start tracking user interactions:

```kotlin
TrustedForm.default.createCertificate { result ->
    when (result) {
        is TrustedResource.Success -> {
            val certificate = result.data
            // Start tracking with this certificate
            TrustedForm.default.startTracking(certificate, activity)
        }
        is TrustedResource.Error -> {
            // Handle error
            Log.e("TrustedForm", "Certificate creation failed: ${result.exception}")
        }
    }
}
```

#### Certificate Creation Requirements

**Prerequisites for Certificate Creation:**
- TrustedForm must be properly configured
- Valid network connectivity
- Valid access token with proper permissions
- Android Application context must be available

**What Happens During Certificate Creation:**
- SDK obtains device information (OS version, screen dimensions, device type)
- SDK retrieves public IP address
- SDK generates unique certificate ID
- Certificate is created on TrustedForm servers
- Local certificate object is returned for tracking

#### Tracking Requirements

**Prerequisites for `startTracking()`:**
- Valid certificate object (from successful `createCertificate()`)
- Valid Activity context (not null)
- Activity must have a valid view hierarchy
- Network connectivity for initial setup

**What Happens When Tracking Starts:**
- Touch listeners are set up on the activity
- Screenshot service is initialized
- Event controller is activated
- Initial screenshot is captured
- Form interaction tracking begins

**Important Notes:**
- Only one tracking session can be active at a time
- If tracking is already active, calling `startTracking()` again will stop the previous session
- Tracking must be stopped when the form is submitted or activity is destroyed
- Screenshots are automatically captured during tracking

### 3. Integrate certificate creation and tracking

Create a TrustedForm certificate and start tracking user interactions in your Fragment:

```kotlin
class YourFormFragment : Fragment() {
    private var currentCertificate: Certificate? = null

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        val composeView = view.findViewById<ComposeView>(R.id.compose_view)
        
        // Create certificate and start tracking
        TrustedForm.default.createCertificate { result ->
            when (result) {
                is TrustedResource.Success -> {
                    currentCertificate = result.data
                    composeView.setContent {
                        TrustedForm.default.startTracking(result.data, requireActivity())
                        YourComposeUI()
                    }
                }
                is TrustedResource.Error -> {
                    Log.e("TrustedForm", "Certificate creation failed: ${result.exception}")
                }
            }
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        // Stop tracking when single form is complete
        currentCertificate?.let { cert ->
            TrustedForm.default.stopTracking(cert, requireActivity())
        }
    }
}
```

**Why use `onViewCreated` for Fragments?**
- UI is ready and view hierarchy exists
- ComposeView is available for `setContent`
- Activity context is valid for `requireActivity()`
- Better lifecycle management for Compose UI

**Tracking Lifecycle Considerations:**
- **Single Form**: Stop tracking in `onDestroyView()` when form is complete
- **Multi-Page Form**: Keep tracking across pages, only stop when form is submitted or abandoned
- **Only one tracking session** can be active at a time
- **Tracking persists** across Fragment navigation within the same Activity

### 4. Add Consent Tags Using TF Element Roles

Use TFElementRole to assign specific roles to form elements for tracking consent information.

#### Available Element Roles

The SDK provides several element roles for different types of form elements:

- **`ConsentTrackedText`** - For text input fields (name, email, phone, etc.)
- **`ConsentTrackedInput`** - For checkboxes, toggles, and other input controls
- **`ConsentLanguage`** - For consent text and terms
- **`ConsentLanguageInput`** - For consent checkboxes
- **`ConsentOptedAdvertiserInput`** - For advertiser selection checkboxes
- **`ConsentOptedAdvertiserName`** - For advertiser name labels
- **`ConsentTrackedField`** - For descriptive fields
- **`Submit`** - For submit buttons

Roles are applied with Compose modifiers (below) or, for native/React Native views, with `View.setTrustedFormRole(role)`.

#### Example Form Implementation

```kotlin
@Composable
fun TrustedFormExample(
    name: MutableState<TextFieldValue>,
    email: MutableState<TextFieldValue>,
    isAgreed: MutableState<Boolean>,
    onSubmit: () -> Unit
) {
    Column(modifier = Modifier.padding(16.dp)) {
        // Text Field - Name
        TextField(
            value = name.value,
            onValueChange = { name.value = it },
            label = { Text("Name") },
            modifier = Modifier.trustedFormTextFieldRole(
                role = TFElementRole.ConsentTrackedText(
                    submissionId = "form-1",
                    label = "name"
                ),
                textState = name
            )
        )

        // Text Field - Email
        TextField(
            value = email.value,
            onValueChange = { email.value = it },
            label = { Text("Email") },
            modifier = Modifier.trustedFormTextFieldRole(
                role = TFElementRole.ConsentTrackedText(
                    submissionId = "form-1",
                    label = "email"
                ),
                textState = email
            )
        )

        // Consent Text
        Text(
            text = "I agree to the terms and conditions",
            modifier = Modifier.consentTextRole(
                role = TFElementRole.ConsentLanguage(
                    submissionId = "form-1"
                )
            )
        )

        // Consent Checkbox
        Row(verticalAlignment = Alignment.CenterVertically) {
            Checkbox(
                checked = isAgreed.value,
                onCheckedChange = { isAgreed.value = it },
                modifier = Modifier.trustedFormToggleRole(
                    role = TFElementRole.ConsentLanguageInput(
                        submissionId = "form-1",
                        label = "I agree to terms"
                    ),
                    isChecked = isAgreed
                )
            )
            Text("I agree to the terms and conditions")
        }

        // Submit Button
        Box(
            modifier = Modifier
                .trustedFormButtonRole(
                    role = TFElementRole.Submit(
                        submissionId = "form-1",
                        label = "Submit"
                    ),
                    title = "Submit",
                    onClick = onSubmit
                )
                .background(MaterialTheme.colorScheme.primary)
                .padding(16.dp)
        ) {
            Text(
                text = "Submit",
                color = MaterialTheme.colorScheme.onPrimary
            )
        }
    }
}
```

### 5. Mark Sensitive Fields

Mark fields containing sensitive information to ensure they are masked in screenshots:

```kotlin
@Composable
fun SensitiveTextField(
    value: String, 
    onValueChange: (String) -> Unit,
    label: String
) {
    TextField(
        value = value,
        onValueChange = onValueChange,
        label = { Text(label) },
        modifier = Modifier.sensitive()
    )
}
```

**Example usage:**

```kotlin
// Credit Card Field
TextField(
    value = creditCard.value,
    onValueChange = { creditCard.value = it },
    label = { Text("Credit Card") },
    modifier = Modifier
        .sensitive()
        .trustedFormTextFieldRole(
            role = TFElementRole.ConsentTrackedText(
                submissionId = "form-1",
                label = "credit-card"
            ),
            textState = creditCard
        )
)
```

For native/React Native views, set `view.isSensitive = true` **before** `setTrustedFormRole(...)`.

### 6. Add Screenshots to Certificates

The SDK captures screenshots automatically during form interactions. There is nothing to call.

> **No manual capture in 0.6.0.** `TrustedForm.default` is typed `TrustedFormPublicApi`, and that
> interface declares only `setupTouchListeners`, `removeTouchListeners`, `startTracking`,
> `stopTracking`, `createCertificate`, `submitForm` and `trackToggleInput`. `addScreenshotTo` is a
> method on the concrete `TrustedForm` class and is not reachable through the public accessor —
> `TrustedForm.default.addScreenshotTo(cert)` fails with `Unresolved reference 'addScreenshotTo'`.

#### Screenshot Requirements

**Prerequisites for Screenshot Capture:**
- Tracking must be active (`startTracking()` called)
- Valid Activity context with view hierarchy
- Activity must be in a visible state
- Sufficient storage space for screenshot files

**When screenshots are captured:**
- When tracking starts (`startTracking()`)
- When tracking stops (`stopTracking()`)
- When submit buttons are tapped (buttons with `TFElementRole.Submit`)

**Screenshot Process:**
1. **Capture**: Screenshot is taken of the current activity view
2. **Masking**: Sensitive fields (marked with `.sensitive()`) are automatically masked
3. **Storage**: Screenshot is saved locally with timestamp
4. **Upload**: Screenshot is uploaded to TrustedForm servers asynchronously
5. **Cleanup**: Local files are cleaned up after successful upload

**Screenshot Features:**
- Sensitive fields are automatically masked with configurable color
- Screenshots are stored locally and uploaded to TrustedForm servers
- Multiple screenshots can be captured per certificate
- Screenshots include timestamps and form state
- Automatic retry mechanism for failed uploads
- Local storage cleanup after successful upload

**Screenshot Troubleshooting:**
- Ensure tracking is active before capturing screenshots
- Check that the activity has a valid view hierarchy
- Verify storage permissions if screenshots fail to save
- Monitor network connectivity for upload failures

### 7. Advanced Form Tracking Example

Here's a more comprehensive example showing multiple element types:

```kotlin
@Composable
fun AdvancedTrustedFormExample(
    firstName: MutableState<TextFieldValue>,
    lastName: MutableState<TextFieldValue>,
    email: MutableState<TextFieldValue>,
    phone: MutableState<TextFieldValue>,
    creditCard: MutableState<TextFieldValue>,
    isMilitary: MutableState<Boolean>,
    advertiserConsents: List<MutableState<Boolean>>,
    consentText: String,
    onSubmit: () -> Unit
) {
    Column(modifier = Modifier.padding(16.dp)) {
        // Name Fields
        TextField(
            value = firstName.value,
            onValueChange = { firstName.value = it },
            label = { Text("First Name") },
            modifier = Modifier.trustedFormTextFieldRole(
                role = TFElementRole.ConsentTrackedText(
                    submissionId = "advanced-form",
                    label = "first-name"
                ),
                textState = firstName
            )
        )

        TextField(
            value = lastName.value,
            onValueChange = { lastName.value = it },
            label = { Text("Last Name") },
            modifier = Modifier.trustedFormTextFieldRole(
                role = TFElementRole.ConsentTrackedText(
                    submissionId = "advanced-form",
                    label = "last-name"
                ),
                textState = lastName
            )
        )

        // Contact Fields
        TextField(
            value = email.value,
            onValueChange = { email.value = it },
            label = { Text("Email Address") },
            modifier = Modifier.trustedFormTextFieldRole(
                role = TFElementRole.ConsentTrackedText(
                    submissionId = "advanced-form",
                    label = "email"
                ),
                textState = email
            )
        )

        TextField(
            value = phone.value,
            onValueChange = { phone.value = it },
            label = { Text("Phone Number") },
            modifier = Modifier.trustedFormTextFieldRole(
                role = TFElementRole.ConsentTrackedText(
                    submissionId = "advanced-form",
                    label = "phone"
                ),
                textState = phone
            )
        )

        // Sensitive Field
        TextField(
            value = creditCard.value,
            onValueChange = { creditCard.value = it },
            label = { Text("Credit Card") },
            modifier = Modifier
                .sensitive()
                .trustedFormTextFieldRole(
                    role = TFElementRole.ConsentTrackedText(
                        submissionId = "advanced-form",
                        label = "credit-card"
                    ),
                    textState = creditCard
                )
        )

        // Military Status Toggle
        Row(verticalAlignment = Alignment.CenterVertically) {
            Checkbox(
                checked = isMilitary.value,
                onCheckedChange = { isMilitary.value = it },
                modifier = Modifier.trustedFormToggleRole(
                    role = TFElementRole.ConsentTrackedInput(
                        submissionId = "advanced-form",
                        label = "military-status"
                    ),
                    isChecked = isMilitary
                )
            )
            Text("Are you or your spouse a military veteran?")
        }

        // Consent Language
        Text(
            text = consentText,
            modifier = Modifier.consentTextRole(
                role = TFElementRole.ConsentLanguage(
                    submissionId = "advanced-form"
                )
            )
        )

        // Advertiser Consent Checkboxes
        Text("Select advertisers you'd like to hear from:", style = MaterialTheme.typography.bodySmall)
        
        val advertisers = listOf("Advertiser A", "Advertiser B", "Advertiser C")
        advertisers.forEachIndexed { index, advertiser ->
            Row(verticalAlignment = Alignment.CenterVertically) {
                Checkbox(
                    checked = advertiserConsents[index].value,
                    onCheckedChange = { advertiserConsents[index].value = it },
                    modifier = Modifier.trustedFormToggleRole(
                        role = TFElementRole.ConsentOptedAdvertiserInput(
                            submissionId = "advanced-form",
                            label = advertiser,
                            index = index
                        ),
                        isChecked = advertiserConsents[index]
                    )
                )
                Text(advertiser)
            }
        }

        // Submit Button
        Box(
            modifier = Modifier
                .trustedFormButtonRole(
                    role = TFElementRole.Submit(
                        submissionId = "advanced-form",
                        label = "Submit Application"
                    ),
                    title = "Submit Application",
                    onClick = onSubmit
                )
                .background(MaterialTheme.colorScheme.primary)
                .padding(16.dp)
        ) {
            Text(
                text = "Submit Application",
                color = MaterialTheme.colorScheme.onPrimary
            )
        }
    }
}
```

### 8. Complete Fragment Integration Example

Here's a complete example showing how to integrate TrustedForm in a Fragment with proper lifecycle management:

```kotlin
class TrustedFormFragment : Fragment() {
    private var currentCertificate: Certificate? = null

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        
        val composeView = view.findViewById<ComposeView>(R.id.compose_view)
        
        // Create certificate and start tracking
        TrustedForm.default.createCertificate { result ->
            when (result) {
                is TrustedResource.Success -> {
                    currentCertificate = result.data
                    composeView.setContent {
                        TrustedForm.default.startTracking(result.data, requireActivity())
                        YourComposeUI()
                    }
                }
                is TrustedResource.Error -> {
                    Log.e("TrustedForm", "Certificate creation failed: ${result.exception}")
                }
            }
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        currentCertificate?.let { cert ->
            TrustedForm.default.stopTracking(cert, requireActivity())
        }
    }
}
```

**Key Points for Fragment Implementation:**
- Use `onViewCreated` instead of `onCreate` for certificate creation
- **Single Form**: Stop tracking in `onDestroyView()` when form is complete
- **Multi-Page Form**: Keep tracking across pages, only stop when form is submitted
- Ensure ComposeView is available before calling `setContent`
- Always call `requireActivity()` for the Activity context
- **Only one tracking session** can be active at a time

---

## React Native Integration

React Native apps use the same Android SDK. Because RN renders native Android views (not Compose), you tag elements with `View.setTrustedFormRole(role)` instead of Compose modifiers, and expose the certificate lifecycle to JS through a native module.

You need three pieces:

1. **A native module** (`TrustedFormModule`) — configure, create certificate, start/stop tracking, submit.
2. **View managers** — one per roled element (text field, toggle, consent text, submit button).
3. **A TypeScript surface** — wraps the module and the native components.

Copy the files below into `android/app/src/main/java/<your-package>/trustedform/`.

### 1. Native Module

```kotlin
package com.yourapp.trustedform

import android.app.Application
import com.activeprospect.trustedform.sdk.api.TrustedForm
import com.activeprospect.trustedform.sdk.api.model.Certificate
import com.activeprospect.trustedform.sdk.api.model.TrustedResource
import com.facebook.react.bridge.Promise
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.bridge.ReactContextBaseJavaModule
import com.facebook.react.bridge.ReactMethod
import com.facebook.react.bridge.ReadableMap
import com.facebook.react.bridge.UiThreadUtil

class TrustedFormModule(
  private val reactContext: ReactApplicationContext,
) : ReactContextBaseJavaModule(reactContext) {

  // Certificates stay native; JS only ever holds the id.
  private val certificates = mutableMapOf<String, Certificate>()

  override fun getName(): String = NAME

  @ReactMethod
  fun configure(config: ReadableMap) {
    TrustedForm.configure(
      appId = config.getString("appId") ?: "",
      apiUrl = config.getString("apiUrl") ?: "",
      certUrl = config.getString("certUrl") ?: "",
      accessToken = config.getString("accessToken") ?: "",
      application = reactContext.applicationContext as Application,
    )
  }

  @ReactMethod
  fun createCertificate(promise: Promise) {
    TrustedForm.default.createCertificate { result ->
      UiThreadUtil.runOnUiThread {
        when (result) {
          is TrustedResource.Success -> {
            certificates[result.data.id] = result.data
            promise.resolve(result.data.id)
          }
          is TrustedResource.Error -> promise.reject(
            "CERTIFICATE_ERROR",
            result.error.message ?: "Failed to create certificate",
          )
        }
      }
    }
  }

  @ReactMethod
  fun startTracking(certificateId: String, promise: Promise) {
    val activity = reactContext.currentActivity
      ?: return promise.reject("NO_ACTIVITY", "No foreground activity available for tracking")
    val cert = certificates[certificateId]
      ?: return promise.reject("NO_CERTIFICATE", "Create a certificate first")

    UiThreadUtil.runOnUiThread {
      TrustedForm.default.startTracking(cert, activity)
      promise.resolve(true)
    }
  }

  @ReactMethod
  fun stopTracking(certificateId: String, promise: Promise) {
    val activity = reactContext.currentActivity
      ?: return promise.reject("NO_ACTIVITY", "No foreground activity available for tracking")
    val cert = certificates[certificateId]
      ?: return promise.reject("NO_CERTIFICATE", "Create a certificate first")

    UiThreadUtil.runOnUiThread {
      TrustedForm.default.stopTracking(cert, activity)
      promise.resolve(true)
    }
  }

  @ReactMethod
  fun submitForm(certificateId: String, submissionId: String, promise: Promise) {
    val cert = certificates[certificateId]
      ?: return promise.reject("NO_CERTIFICATE", "Create a certificate first")

    UiThreadUtil.runOnUiThread {
      TrustedForm.default.submitForm(submissionId = submissionId)
      promise.resolve(true)
    }
  }

  /**
   * Programmatic toggle tracking for a consent input that is NOT a native
   * TrustedFormToggle view (e.g. an RN-drawn Switch).
   */
  @ReactMethod
  fun trackToggleInput(options: ReadableMap, promise: Promise) {
    val submissionId = options.getString("submissionId")
      ?: return promise.reject("NO_SUBMISSION_ID", "submissionId is required")

    UiThreadUtil.runOnUiThread {
      TrustedForm.default.trackToggleInput(
        submissionId = submissionId,
        label = options.getString("label") ?: "",
        isOn = options.hasKey("isOn") && options.getBoolean("isOn"),
        roleType = options.getString("roleType") ?: "consentOptedAdvertiserInput",
        index = if (options.hasKey("index") && !options.isNull("index")) options.getInt("index") else null,
      )
      promise.resolve(true)
    }
  }

  companion object {
    const val NAME = "TrustedFormModule"
  }
}
```

### 2. Text Field

The value the user types has to reach the host app — a lead form submits it to its own backend —
so the view emits a change event and accepts a `value` prop back. That round trip introduces a
staleness race; see [Controlled values](#controlled-values-and-the-staleness-race) below for why
`mostRecentEventCount` exists.

```kotlin
package com.yourapp.trustedform

import android.text.Editable
import android.text.TextWatcher
import androidx.appcompat.widget.AppCompatEditText
import com.activeprospect.trustedform.sdk.api.extensions.isSensitive
import com.activeprospect.trustedform.sdk.api.model.TFElementRole
import com.activeprospect.trustedform.sdk.api.setTrustedFormRole
import com.facebook.react.uimanager.ThemedReactContext
import com.facebook.react.uimanager.UIManagerHelper

class TrustedFormTextFieldView(
  private val reactContext: ThemedReactContext,
) : AppCompatEditText(reactContext) {
  var tfSubmissionId: String? = null
  var tfLabel: String = ""
  var tfSensitive: Boolean = false

  /** Last event count JS has seen. Renders older than [nativeEventCount] are stale. */
  var mostRecentEventCount: Int = 0
  var pendingValue: String? = null

  private var nativeEventCount = 0
  private var appliedRoleKey: String? = null
  private var applyingFromJs = false

  init {
    // Additive: the SDK installs its own TextWatcher, this one only reports to JS.
    addTextChangedListener(object : TextWatcher {
      override fun beforeTextChanged(s: CharSequence?, start: Int, count: Int, after: Int) = Unit
      override fun onTextChanged(s: CharSequence?, start: Int, before: Int, count: Int) = Unit
      override fun afterTextChanged(s: Editable?) {
        if (applyingFromJs) return
        nativeEventCount++
        val dispatcher = UIManagerHelper.getEventDispatcher(reactContext) ?: return
        dispatcher.dispatchEvent(
          TextChangeEvent(
            UIManagerHelper.getSurfaceId(this@TrustedFormTextFieldView),
            id,
            s?.toString().orEmpty(),
            nativeEventCount,
          ),
        )
      }
    })
  }

  /**
   * Applies the value JS sent, but only if that render saw every change this view has emitted.
   * A render computed from older text would otherwise overwrite newer keystrokes.
   */
  fun applyPendingValue() {
    val value = pendingValue ?: return
    pendingValue = null
    if (mostRecentEventCount != nativeEventCount) return
    if (value == text?.toString()) return

    applyingFromJs = true
    setText(value)
    setSelection(text?.length ?: 0)
    applyingFromJs = false
  }

  /** Re-registers only when the role identity changes, so listeners are not stacked per keystroke. */
  fun updateTrustedFormRole() {
    val submissionId = tfSubmissionId ?: return
    if (tfLabel.isBlank()) return

    val roleKey = "$submissionId|$tfLabel|$tfSensitive"
    if (roleKey == appliedRoleKey) return

    // Flag sensitivity first so the SDK redacts the value it reads on registration.
    isSensitive = tfSensitive
    setTrustedFormRole(
      TFElementRole.ConsentTrackedText(submissionId = submissionId, label = tfLabel),
    )
    appliedRoleKey = roleKey
  }
}
```

```kotlin
package com.yourapp.trustedform

import com.facebook.react.uimanager.SimpleViewManager
import com.facebook.react.uimanager.ThemedReactContext
import com.facebook.react.uimanager.annotations.ReactProp

class TrustedFormTextFieldManager : SimpleViewManager<TrustedFormTextFieldView>() {
  override fun getName(): String = REACT_CLASS

  override fun createViewInstance(reactContext: ThemedReactContext) =
    TrustedFormTextFieldView(reactContext).apply {
      setPadding(24, 24, 24, 24)
      setBackgroundResource(android.R.drawable.edit_text)
    }

  @ReactProp(name = "submissionId")
  fun setSubmissionId(view: TrustedFormTextFieldView, submissionId: String?) {
    view.tfSubmissionId = submissionId
  }

  @ReactProp(name = "label")
  fun setLabel(view: TrustedFormTextFieldView, label: String?) {
    view.tfLabel = label ?: ""
  }

  @ReactProp(name = "placeholder")
  fun setPlaceholder(view: TrustedFormTextFieldView, placeholder: String?) {
    view.hint = placeholder
  }

  @ReactProp(name = "multiline", defaultBoolean = false)
  fun setMultiline(view: TrustedFormTextFieldView, multiline: Boolean) {
    view.isSingleLine = !multiline
    if (multiline) {
      view.minLines = 3
      view.maxLines = 6
    }
  }

  @ReactProp(name = "sensitive", defaultBoolean = false)
  fun setSensitive(view: TrustedFormTextFieldView, sensitive: Boolean) {
    view.tfSensitive = sensitive
  }

  // Held, not applied: `value` and `mostRecentEventCount` arrive in the same batch in
  // arbitrary order, and the value can only be judged stale once the count is known.
  @ReactProp(name = "value")
  fun setValue(view: TrustedFormTextFieldView, value: String?) {
    view.pendingValue = value
  }

  @ReactProp(name = "mostRecentEventCount", defaultInt = 0)
  fun setMostRecentEventCount(view: TrustedFormTextFieldView, count: Int) {
    view.mostRecentEventCount = count
  }

  // Props arrive one at a time; act once the batch is complete.
  override fun onAfterUpdateTransaction(view: TrustedFormTextFieldView) {
    super.onAfterUpdateTransaction(view)
    view.updateTrustedFormRole()
    view.applyPendingValue()
  }

  override fun getExportedCustomDirectEventTypeConstants(): Map<String, Any> =
    mapOf(TextChangeEvent.EVENT_NAME to mapOf("registrationName" to "onTextChange"))

  companion object {
    const val REACT_CLASS = "TrustedFormTextField"
  }
}
```

### 3. Toggle (checkbox / switch)

Same contract as the text field: a `checked` prop in, a change event out, guarded by the event
count.

```kotlin
package com.yourapp.trustedform

import androidx.appcompat.widget.AppCompatCheckBox
import com.activeprospect.trustedform.sdk.api.extensions.isSensitive
import com.activeprospect.trustedform.sdk.api.model.TFElementRole
import com.activeprospect.trustedform.sdk.api.setTrustedFormRole
import com.facebook.react.uimanager.ThemedReactContext
import com.facebook.react.uimanager.UIManagerHelper

class TrustedFormToggleView(
  private val reactContext: ThemedReactContext,
) : AppCompatCheckBox(reactContext) {
  var tfSubmissionId: String? = null
  var tfLabel: String = ""
  var tfRoleType: String = "consentOptedAdvertiserInput"
  var tfIndex: Int = 0
  var tfSensitive: Boolean = false

  var mostRecentEventCount: Int = 0
  var pendingChecked: Boolean? = null

  private var nativeEventCount = 0
  private var appliedRoleKey: String? = null
  private var applyingFromJs = false

  /** Fires on user tap. Additive to the SDK's checked listener, which it does not replace. */
  override fun toggle() {
    super.toggle()
    if (applyingFromJs) return
    nativeEventCount++
    val dispatcher = UIManagerHelper.getEventDispatcher(reactContext) ?: return
    dispatcher.dispatchEvent(
      ToggleChangeEvent(UIManagerHelper.getSurfaceId(this), id, isChecked, nativeEventCount),
    )
  }

  fun applyPendingChecked() {
    val value = pendingChecked ?: return
    pendingChecked = null
    if (mostRecentEventCount != nativeEventCount) return
    if (value == isChecked) return

    applyingFromJs = true
    isChecked = value
    applyingFromJs = false
  }

  fun updateTrustedFormRole() {
    val submissionId = tfSubmissionId ?: return
    if (tfLabel.isBlank()) return

    val roleKey = "$submissionId|$tfLabel|$tfRoleType|$tfIndex|$tfSensitive"
    if (roleKey == appliedRoleKey) return

    val role = when (tfRoleType) {
      "consentTrackedInput" ->
        TFElementRole.ConsentTrackedInput(submissionId, tfLabel, tfIndex)
      "consentLanguageInput" ->
        TFElementRole.ConsentLanguageInput(submissionId, tfLabel, tfIndex)
      else ->
        TFElementRole.ConsentOptedAdvertiserInput(submissionId, tfLabel, tfIndex)
    }

    isSensitive = tfSensitive
    // The SDK wraps the checked-change listener; the checkbox still toggles natively.
    setTrustedFormRole(role)
    appliedRoleKey = roleKey
  }
}
```

```kotlin
package com.yourapp.trustedform

import com.facebook.react.uimanager.SimpleViewManager
import com.facebook.react.uimanager.ThemedReactContext
import com.facebook.react.uimanager.annotations.ReactProp

class TrustedFormToggleManager : SimpleViewManager<TrustedFormToggleView>() {
  override fun getName(): String = REACT_CLASS

  override fun createViewInstance(reactContext: ThemedReactContext) =
    TrustedFormToggleView(reactContext)

  @ReactProp(name = "submissionId")
  fun setSubmissionId(view: TrustedFormToggleView, submissionId: String?) {
    view.tfSubmissionId = submissionId
  }

  @ReactProp(name = "label")
  fun setLabel(view: TrustedFormToggleView, label: String?) {
    view.tfLabel = label ?: ""
  }

  @ReactProp(name = "roleType")
  fun setRoleType(view: TrustedFormToggleView, roleType: String?) {
    view.tfRoleType = roleType ?: "consentOptedAdvertiserInput"
  }

  @ReactProp(name = "index", defaultInt = 0)
  fun setIndex(view: TrustedFormToggleView, index: Int) {
    view.tfIndex = index
  }

  @ReactProp(name = "sensitive", defaultBoolean = false)
  fun setSensitive(view: TrustedFormToggleView, sensitive: Boolean) {
    view.tfSensitive = sensitive
  }

  @ReactProp(name = "checked")
  fun setChecked(view: TrustedFormToggleView, checked: Boolean) {
    view.pendingChecked = checked
  }

  @ReactProp(name = "mostRecentEventCount", defaultInt = 0)
  fun setMostRecentEventCount(view: TrustedFormToggleView, count: Int) {
    view.mostRecentEventCount = count
  }

  override fun onAfterUpdateTransaction(view: TrustedFormToggleView) {
    super.onAfterUpdateTransaction(view)
    view.updateTrustedFormRole()
    view.applyPendingChecked()
  }

  override fun getExportedCustomDirectEventTypeConstants(): Map<String, Any> =
    mapOf(ToggleChangeEvent.EVENT_NAME to mapOf("registrationName" to "onToggleChange"))

  companion object {
    const val REACT_CLASS = "TrustedFormToggle"
  }
}
```

### 4. Consent Text

`fontSize` is a prop because the RN side needs to measure this text to give the view a height —
see [Native views need explicit heights](#native-views-need-explicit-heights).

```kotlin
package com.yourapp.trustedform

import android.util.TypedValue
import androidx.appcompat.widget.AppCompatTextView
import com.activeprospect.trustedform.sdk.api.extensions.isSensitive
import com.activeprospect.trustedform.sdk.api.model.TFElementRole
import com.activeprospect.trustedform.sdk.api.setTrustedFormRole
import com.facebook.react.uimanager.ThemedReactContext

class TrustedFormConsentTextView(
  reactContext: ThemedReactContext,
) : AppCompatTextView(reactContext) {
  var tfSubmissionId: String? = null
  var tfRoleType: String = "consentLanguage"
  var tfLabel: String = ""
  var tfIndex: Int = 0
  var tfSensitive: Boolean = false

  private var appliedRoleKey: String? = null

  init {
    setTextSize(TypedValue.COMPLEX_UNIT_SP, DEFAULT_TEXT_SIZE_SP)
  }

  fun updateTrustedFormRole() {
    val submissionId = tfSubmissionId ?: return

    val roleKey = "$submissionId|$tfRoleType|$tfLabel|$tfIndex|$tfSensitive"
    if (roleKey == appliedRoleKey) return

    val role = when (tfRoleType) {
      "consentTrackedText" -> TFElementRole.ConsentTrackedText(submissionId, tfLabel)
      "consentTrackedField" -> TFElementRole.ConsentTrackedField(submissionId, tfIndex)
      "consentOptedAdvertiserName" -> TFElementRole.ConsentOptedAdvertiserName(submissionId, tfIndex)
      else -> TFElementRole.ConsentLanguage(submissionId)
    }

    isSensitive = tfSensitive
    setTrustedFormRole(role)
    appliedRoleKey = roleKey
  }

  companion object {
    const val DEFAULT_TEXT_SIZE_SP = 13f
  }
}
```

```kotlin
package com.yourapp.trustedform

import android.util.TypedValue
import com.facebook.react.uimanager.SimpleViewManager
import com.facebook.react.uimanager.ThemedReactContext
import com.facebook.react.uimanager.annotations.ReactProp

class TrustedFormConsentTextManager : SimpleViewManager<TrustedFormConsentTextView>() {
  override fun getName(): String = REACT_CLASS

  override fun createViewInstance(reactContext: ThemedReactContext) =
    TrustedFormConsentTextView(reactContext)

  @ReactProp(name = "submissionId")
  fun setSubmissionId(view: TrustedFormConsentTextView, submissionId: String?) {
    view.tfSubmissionId = submissionId
  }

  @ReactProp(name = "text")
  fun setText(view: TrustedFormConsentTextView, text: String?) {
    view.text = text
  }

  // Must match the RN <Text> used to measure the height (see React Native Notes).
  @ReactProp(name = "fontSize", defaultFloat = TrustedFormConsentTextView.DEFAULT_TEXT_SIZE_SP)
  fun setFontSize(view: TrustedFormConsentTextView, fontSize: Float) {
    view.setTextSize(TypedValue.COMPLEX_UNIT_SP, fontSize)
  }

  @ReactProp(name = "roleType")
  fun setRoleType(view: TrustedFormConsentTextView, roleType: String?) {
    view.tfRoleType = roleType ?: "consentLanguage"
  }

  @ReactProp(name = "label")
  fun setLabel(view: TrustedFormConsentTextView, label: String?) {
    view.tfLabel = label ?: ""
  }

  @ReactProp(name = "index", defaultInt = 0)
  fun setIndex(view: TrustedFormConsentTextView, index: Int) {
    view.tfIndex = index
  }

  @ReactProp(name = "sensitive", defaultBoolean = false)
  fun setSensitive(view: TrustedFormConsentTextView, sensitive: Boolean) {
    view.tfSensitive = sensitive
  }

  override fun onAfterUpdateTransaction(view: TrustedFormConsentTextView) {
    super.onAfterUpdateTransaction(view)
    view.updateTrustedFormRole()
  }

  companion object {
    const val REACT_CLASS = "TrustedFormConsentText"
  }
}
```

### 5. Submit Button

The SDK owns the click listener on a `Submit` role, so pass your press handler through the
`onClick` parameter of `setTrustedFormRole` and forward it to JS as an event.

All three event classes live in one file:

```kotlin
package com.yourapp.trustedform

import com.facebook.react.bridge.Arguments
import com.facebook.react.bridge.WritableMap
import com.facebook.react.uimanager.events.Event

/** Text changed natively. [eventCount] is echoed back by JS as `mostRecentEventCount`. */
class TextChangeEvent(
  surfaceId: Int,
  viewTag: Int,
  private val text: String,
  private val eventCount: Int,
) : Event<TextChangeEvent>(surfaceId, viewTag) {
  override fun getEventName(): String = EVENT_NAME

  override fun getEventData(): WritableMap = Arguments.createMap().apply {
    putString("text", text)
    putInt("eventCount", eventCount)
  }

  companion object {
    const val EVENT_NAME = "topTextChange"
  }
}

/** Toggle changed natively. [eventCount] is echoed back by JS as `mostRecentEventCount`. */
class ToggleChangeEvent(
  surfaceId: Int,
  viewTag: Int,
  private val checked: Boolean,
  private val eventCount: Int,
) : Event<ToggleChangeEvent>(surfaceId, viewTag) {
  override fun getEventName(): String = EVENT_NAME

  override fun getEventData(): WritableMap = Arguments.createMap().apply {
    putBoolean("checked", checked)
    putInt("eventCount", eventCount)
  }

  companion object {
    const val EVENT_NAME = "topToggleChange"
  }
}

/** Submit button pressed. */
class SubmitPressEvent(surfaceId: Int, viewTag: Int) : Event<SubmitPressEvent>(surfaceId, viewTag) {
  override fun getEventName(): String = EVENT_NAME
  override fun getEventData(): WritableMap = Arguments.createMap()

  companion object {
    const val EVENT_NAME = "topSubmit"
  }
}
```

```kotlin
package com.yourapp.trustedform

import androidx.appcompat.widget.AppCompatButton
import com.activeprospect.trustedform.sdk.api.extensions.isSensitive
import com.activeprospect.trustedform.sdk.api.model.TFElementRole
import com.activeprospect.trustedform.sdk.api.setTrustedFormRole
import com.facebook.react.uimanager.ThemedReactContext
import com.facebook.react.uimanager.UIManagerHelper

class TrustedFormSubmitButtonView(
  private val reactContext: ThemedReactContext,
) : AppCompatButton(reactContext) {
  var tfSubmissionId: String? = null
  var tfLabel: String = "Submit"
  var tfSensitive: Boolean = false

  private var appliedRoleKey: String? = null

  fun updateTrustedFormRole() {
    val submissionId = tfSubmissionId ?: return

    val roleKey = "$submissionId|$tfLabel|$tfSensitive"
    if (roleKey == appliedRoleKey) return

    isSensitive = tfSensitive
    // The SDK records the submit tap (value + coordinates), then invokes this callback.
    setTrustedFormRole(
      TFElementRole.Submit(submissionId = submissionId, label = tfLabel),
    ) {
      emitSubmitEvent()
    }
    appliedRoleKey = roleKey
  }

  private fun emitSubmitEvent() {
    val dispatcher = UIManagerHelper.getEventDispatcher(reactContext) ?: return
    dispatcher.dispatchEvent(SubmitPressEvent(UIManagerHelper.getSurfaceId(this), id))
  }
}
```

```kotlin
package com.yourapp.trustedform

import com.facebook.react.uimanager.SimpleViewManager
import com.facebook.react.uimanager.ThemedReactContext
import com.facebook.react.uimanager.annotations.ReactProp

class TrustedFormSubmitButtonManager : SimpleViewManager<TrustedFormSubmitButtonView>() {
  override fun getName(): String = REACT_CLASS

  override fun createViewInstance(reactContext: ThemedReactContext) =
    TrustedFormSubmitButtonView(reactContext).apply {
      isClickable = true
      isFocusable = true
    }

  @ReactProp(name = "submissionId")
  fun setSubmissionId(view: TrustedFormSubmitButtonView, submissionId: String?) {
    view.tfSubmissionId = submissionId
  }

  @ReactProp(name = "label")
  fun setLabel(view: TrustedFormSubmitButtonView, label: String?) {
    view.tfLabel = label ?: "Submit"
  }

  @ReactProp(name = "title")
  fun setTitle(view: TrustedFormSubmitButtonView, title: String?) {
    view.text = title ?: "Submit"
  }

  @ReactProp(name = "sensitive", defaultBoolean = false)
  fun setSensitive(view: TrustedFormSubmitButtonView, sensitive: Boolean) {
    view.tfSensitive = sensitive
  }

  override fun onAfterUpdateTransaction(view: TrustedFormSubmitButtonView) {
    super.onAfterUpdateTransaction(view)
    view.updateTrustedFormRole()
  }

  override fun getExportedCustomDirectEventTypeConstants(): Map<String, Any> =
    mapOf(SubmitPressEvent.EVENT_NAME to mapOf("registrationName" to "onSubmit"))

  companion object {
    const val REACT_CLASS = "TrustedFormSubmitButton"
  }
}
```

### 6. Register the Package

`createViewManagers` is declared on `ReactPackage` as
`List<ViewManager<in Nothing, in Nothing>>`; matching that signature exactly is the safest form.
`createNativeModules` is deprecated in favour of `BaseReactPackage.getModule`, and overriding it
warns — note that `@Suppress("DEPRECATION")` does **not** silence this diagnostic, only
`@Suppress("OVERRIDE_DEPRECATION")` does.

```kotlin
package com.yourapp.trustedform

import com.facebook.react.ReactPackage
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.uimanager.ViewManager

class TrustedFormPackage : ReactPackage {
  // ReactPackage.createNativeModules is deprecated in favour of BaseReactPackage.getModule;
  // @Suppress("DEPRECATION") does not silence an override of a deprecated member.
  @Suppress("OVERRIDE_DEPRECATION")
  override fun createNativeModules(reactContext: ReactApplicationContext): List<NativeModule> =
    listOf(TrustedFormModule(reactContext))

  override fun createViewManagers(
    reactContext: ReactApplicationContext,
  ): List<ViewManager<in Nothing, in Nothing>> =
    listOf(
      TrustedFormSubmitButtonManager(),
      TrustedFormTextFieldManager(),
      TrustedFormToggleManager(),
      TrustedFormConsentTextManager(),
    )
}
```

Add it in `MainApplication.kt`:

```kotlin
override val reactHost: ReactHost by lazy {
  getDefaultReactHost(
    context = applicationContext,
    packageList = PackageList(this).packages.apply {
      add(com.yourapp.trustedform.TrustedFormPackage())
    },
  )
}
```

### 7. TypeScript Surface

`src/trustedform/index.ts`. The three hooks at the bottom are what keep the
[staleness race](#controlled-values-and-the-staleness-race) and the
[height problem](#native-views-need-explicit-heights) out of every screen that uses a field.

```typescript
import {useCallback, useState} from 'react';
import {
  LayoutChangeEvent,
  NativeModules,
  NativeSyntheticEvent,
  requireNativeComponent,
  ViewStyle,
} from 'react-native';

const {TrustedFormModule} = NativeModules;

export type TrustedFormConfig = {
  appId: string;
  apiUrl: string;
  certUrl: string;
  accessToken: string;
};

export type TrackToggleInputOptions = {
  submissionId: string;
  label: string;
  isOn: boolean;
  roleType?: 'consentOptedAdvertiserInput' | 'consentTrackedInput';
  index?: number;
};

export const TrustedForm = {
  configure: (config: TrustedFormConfig) => TrustedFormModule.configure(config),
  createCertificate: (): Promise<string> => TrustedFormModule.createCertificate(),
  startTracking: (certificateId: string): Promise<boolean> =>
    TrustedFormModule.startTracking(certificateId),
  stopTracking: (certificateId: string): Promise<boolean> =>
    TrustedFormModule.stopTracking(certificateId),
  submitForm: (certificateId: string, submissionId: string): Promise<boolean> =>
    TrustedFormModule.submitForm(certificateId, submissionId),
  /** For consent toggles drawn by RN rather than by TrustedFormToggle. */
  trackToggleInput: (options: TrackToggleInputOptions): Promise<boolean> =>
    TrustedFormModule.trackToggleInput(options),
};

export type TextChangePayload = {text: string; eventCount: number};
export type ToggleChangePayload = {checked: boolean; eventCount: number};

type NativeFieldProps = {
  submissionId: string;
  label: string;
  style?: ViewStyle;
};

type TextFieldProps = NativeFieldProps & {
  placeholder?: string;
  multiline?: boolean;
  sensitive?: boolean;
  value?: string;
  /** Highest eventCount JS has processed. Native ignores stale values. */
  mostRecentEventCount?: number;
  onTextChange?: (event: NativeSyntheticEvent<TextChangePayload>) => void;
};

type ToggleProps = NativeFieldProps & {
  roleType?: 'consentTrackedInput' | 'consentOptedAdvertiserInput' | 'consentLanguageInput';
  index?: number;
  sensitive?: boolean;
  checked?: boolean;
  mostRecentEventCount?: number;
  onToggleChange?: (event: NativeSyntheticEvent<ToggleChangePayload>) => void;
};

type ConsentTextProps = {
  submissionId: string;
  text: string;
  roleType?:
    | 'consentLanguage'
    | 'consentTrackedText'
    | 'consentTrackedField'
    | 'consentOptedAdvertiserName';
  label?: string;
  index?: number;
  sensitive?: boolean;
  /** Must match the RN <Text> used to measure this view's height. */
  fontSize?: number;
  style?: ViewStyle;
};

type SubmitButtonProps = {
  submissionId: string;
  label: string;
  title: string;
  sensitive?: boolean;
  style?: ViewStyle;
  onSubmit?: (event: NativeSyntheticEvent<Record<string, never>>) => void;
};

export const TrustedFormTextField =
  requireNativeComponent<TextFieldProps>('TrustedFormTextField');
export const TrustedFormToggle =
  requireNativeComponent<ToggleProps>('TrustedFormToggle');
export const TrustedFormConsentText =
  requireNativeComponent<ConsentTextProps>('TrustedFormConsentText');
export const TrustedFormSubmitButton =
  requireNativeComponent<SubmitButtonProps>('TrustedFormSubmitButton');

/**
 * Owns a field's value and the event count that tells native whether a render is current.
 * Spread `props` onto the component; read `value` for your own submit payload.
 */
export function useTrustedFormField(initial: string = '') {
  const [value, setValue] = useState(initial);
  const [eventCount, setEventCount] = useState(0);

  const onTextChange = useCallback(
    (event: NativeSyntheticEvent<TextChangePayload>) => {
      setEventCount(event.nativeEvent.eventCount);
      setValue(event.nativeEvent.text);
    },
    [],
  );

  return {
    value,
    setValue,
    props: {value, mostRecentEventCount: eventCount, onTextChange},
  };
}

export function useTrustedFormToggle(initial: boolean = false) {
  const [checked, setChecked] = useState(initial);
  const [eventCount, setEventCount] = useState(0);

  const onToggleChange = useCallback(
    (event: NativeSyntheticEvent<ToggleChangePayload>) => {
      setEventCount(event.nativeEvent.eventCount);
      setChecked(event.nativeEvent.checked);
    },
    [],
  );

  return {
    checked,
    setChecked,
    props: {checked, mostRecentEventCount: eventCount, onToggleChange},
  };
}

/**
 * Measures an invisible RN <Text> so a roled native view can be given a real height.
 * Yoga does not measure native view content, so without this they collapse to zero.
 */
export function useMeasuredHeight() {
  const [height, setHeight] = useState(0);

  const onLayout = useCallback((event: LayoutChangeEvent) => {
    setHeight(Math.ceil(event.nativeEvent.layout.height));
  }, []);

  return {height, onLayout};
}
```

### 8. Use It From JS

Configure once, create a certificate, start tracking, and tag the form. `name.value`,
`email.value` and `agreed.checked` are the values your own backend submission uses.

```tsx
import React, {useEffect, useState} from 'react';
import {StyleSheet, Text, View} from 'react-native';
import {
  TrustedForm,
  TrustedFormConsentText,
  TrustedFormSubmitButton,
  TrustedFormTextField,
  TrustedFormToggle,
  useMeasuredHeight,
  useTrustedFormField,
  useTrustedFormToggle,
} from './trustedform';

const SUBMISSION_ID = 'contact-info-screen';
const CONSENT_TEXT = 'I agree to be contacted about products and services.';

export function ContactForm() {
  const [certificateId, setCertificateId] = useState<string | null>(null);

  const name = useTrustedFormField();
  const email = useTrustedFormField();
  const agreed = useTrustedFormToggle();
  const consent = useMeasuredHeight();

  useEffect(() => {
    TrustedForm.configure({
      appId: 'your-app-id',
      apiUrl: 'https://api.trustedform.com',
      certUrl: 'https://cert.trustedform.com',
      accessToken: 'your-access-token',
    });

    (async () => {
      try {
        const id = await TrustedForm.createCertificate();
        setCertificateId(id);
        await TrustedForm.startTracking(id);
      } catch (error) {
        console.warn('TrustedForm bootstrap failed', error);
      }
    })();
  }, []);

  useEffect(() => {
    return () => {
      if (certificateId) {
        TrustedForm.stopTracking(certificateId);
      }
    };
  }, [certificateId]);

  const onSubmit = () => {
    // name.value / email.value / agreed.checked are the values to POST to your backend.
    console.log(name.value, email.value, agreed.checked);
  };

  return (
    <View>
      <TrustedFormTextField
        {...name.props}
        style={styles.input}
        submissionId={SUBMISSION_ID}
        label="Name"
        placeholder="Jane Doe"
        sensitive
      />

      <TrustedFormTextField
        {...email.props}
        style={styles.input}
        submissionId={SUBMISSION_ID}
        label="Email Address"
        placeholder="jane@example.com"
      />

      {/* Measured off-screen, then applied as an explicit height. */}
      <View>
        <Text style={[styles.consentMeasure, styles.hidden]} onLayout={consent.onLayout}>
          {CONSENT_TEXT}
        </Text>
        {consent.height > 0 && (
          <TrustedFormConsentText
            style={{height: consent.height}}
            submissionId={SUBMISSION_ID}
            text={CONSENT_TEXT}
            fontSize={13}
          />
        )}
      </View>

      <TrustedFormToggle
        {...agreed.props}
        style={styles.toggle}
        submissionId={SUBMISSION_ID}
        label="I agree to terms"
        roleType="consentLanguageInput"
      />

      <TrustedFormSubmitButton
        style={styles.submit}
        submissionId={SUBMISSION_ID}
        label="Submit"
        title="Submit"
        onSubmit={onSubmit}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  // Native views are not measured by Yoga — every one needs an explicit height.
  input: {height: 56},
  toggle: {height: 48, width: 48},
  submit: {height: 48},
  consentMeasure: {fontSize: 13, lineHeight: 18},
  hidden: {position: 'absolute', opacity: 0},
});
```

### React Native Notes

- **Apply the role after props settle.** RN sets props one at a time; call `updateTrustedFormRole()` from `onAfterUpdateTransaction`, not from individual `@ReactProp` setters.
- **Re-register a role only when its identity changes.** `onAfterUpdateTransaction` runs on *every* prop update — once a controlled `value` is in play, that is every keystroke. Since the SDK wraps focus and checked-change listeners, calling `setTrustedFormRole` each time stacks them. Cache a key built from submissionId / label / roleType / index / sensitivity and early-return when it is unchanged, as every view above does.
- **Set `isSensitive` before `setTrustedFormRole`.** The SDK reads the field value on registration; flagging afterwards leaves the first value unredacted.
- **Listener ownership.** The SDK wraps focus and checked-change listeners (yours still run). It *owns* the touch listener on tap-tracked roles and the click listener when you pass `onClick` — route your handler through that parameter rather than calling `setOnClickListener` yourself.
- **RN-drawn toggles.** A JS `Switch` is not a native `CompoundButton`, so it cannot carry a role. Use `TrustedForm.trackToggleInput({...})` to record its changes.
- **Submit.** Tapping a `TrustedFormSubmitButton` records the submit interaction automatically. Use `TrustedForm.submitForm(certificateId, submissionId)` only for a submit that has no roled button.
- **Certificates stay native.** JS receives only the certificate id; the module keeps the `Certificate` object.
- **New architecture.** The legacy `SimpleViewManager`s above run under `newArchEnabled=true` through RN's interop layer; no Fabric-specific configuration is required.

#### Controlled values and the staleness race

The SDK reads field values for the certificate, but your app still needs them for its own
submission — so the value has to travel to JS and back. That round trip (native change event → JS
state → re-render → `value` prop down) is slower than a fast typist, and a render carrying a value
computed from older text will land after newer keystrokes and overwrite them. Typing `Jane` into a
naive implementation lands as `Jan`; a field that reformats as you type (`123456789` into an SSN
mask) loses more.

React Native's own `TextInput` solves this with an event counter, which is what the code above
implements:

1. Native increments `nativeEventCount` on every change it emits and includes it in the payload.
2. JS echoes the last count it processed back down as `mostRecentEventCount`.
3. Native applies an incoming `value` **only** when `mostRecentEventCount == nativeEventCount`.
   Anything else is a render that has not seen the latest keystroke, and is ignored.

Two details make it work: the value is applied in `onAfterUpdateTransaction` rather than in the
`@ReactProp` setter (within one batch `value` and `mostRecentEventCount` arrive in arbitrary
order, so the value can only be judged once the count is known), and native suppresses its own
change event while writing a JS-supplied value, so echoes do not inflate the counter.

`useTrustedFormField` and `useTrustedFormToggle` wrap all of this; use them rather than wiring
`value`/`mostRecentEventCount` by hand.

#### Native views need explicit heights

`AppCompatEditText`, `AppCompatTextView`, `AppCompatButton` and `AppCompatCheckBox` rendered
through a `SimpleViewManager` are laid out by Yoga, which does not measure a native view's
content. Without an explicit height in the RN style every one of them collapses to zero and the
form renders blank. Give each roled view a height in its `style`.

Consent language is the hard case: it is the one view whose full text must be legible in the
certificate screenshot, so a fixed height either clips the copy or wastes space, and the right
value depends on device width and font scale. Measure it instead — lay out an invisible RN
`<Text>` with the same copy, `fontSize` and `lineHeight`, take the height from its `onLayout`, and
apply that to the native view (`useMeasuredHeight` above). Pass the same `fontSize` to
`TrustedFormConsentText` so the measured text and the rendered text match.

---

## Best Practices

1. **Always start tracking before displaying forms** - Ensure tracking is active before users interact with form elements
2. **Stop tracking when forms are submitted or dismissed** - Clean up resources to prevent memory leaks
3. **Use appropriate element roles** - Choose the correct `TFElementRole` type for each form component
4. **Mark sensitive fields appropriately** - Use `.sensitive()` (Compose) or `isSensitive = true` (native/RN) for fields containing PII
5. **Maintain unique submission IDs** - Use different submission IDs for different forms or form steps
6. **Handle errors gracefully** - Always handle `TrustedResource.Error` cases (rejected promises in React Native)
7. **Clean up resources** - Stop tracking in `onDestroy()`, `onDestroyView()`, or the RN effect cleanup
8. **Test thoroughly** - Verify that all form interactions are properly tracked
9. **Use meaningful labels** - Provide descriptive labels for better certificate documentation
10. **Consider form state** - Track form state changes and user interactions comprehensively

## Implementation Checklist

### Before You Start
- [ ] TrustedForm SDK is properly configured in Application class (or via the RN bridge at app startup)
- [ ] All required configuration parameters are valid
- [ ] Network connectivity is available
- [ ] Activity context is valid and accessible

### Certificate Creation
- [ ] Call `createCertificate()` before starting tracking
- [ ] Handle both success and error cases
- [ ] Store certificate reference for later use
- [ ] Verify certificate creation before proceeding

### Tracking Setup
- [ ] Call `startTracking()` only after successful certificate creation
- [ ] Ensure Activity has valid view hierarchy
- [ ] Verify tracking is active before user interactions
- [ ] Test that form elements are properly tracked

### Screenshot Management
- [ ] Verify tracking is active for automatic screenshots
- [ ] Mark sensitive fields with `.sensitive()` modifier
- [ ] Test manual screenshot capture if needed
- [ ] Monitor screenshot upload success/failure

### Form Implementation
- [ ] Apply correct `TFElementRole` to each form element
- [ ] Use appropriate modifiers for each element type
- [ ] Test all form interactions are tracked
- [ ] Verify sensitive field masking works

### React Native
- [ ] `TrustedFormPackage` registered in `MainApplication`
- [ ] `minSdkVersion` is 26 or higher
- [ ] Roles applied from `onAfterUpdateTransaction`, and re-applied only when the role identity changes
- [ ] Controlled fields use the `mostRecentEventCount` guard (via `useTrustedFormField` / `useTrustedFormToggle`)
- [ ] Every roled native view has an explicit height; consent text height is measured
- [ ] Submit handler passed through `setTrustedFormRole`'s `onClick`
- [ ] RN-drawn toggles routed through `trackToggleInput`

### Cleanup
- [ ] Stop tracking when form is submitted
- [ ] Stop tracking when Activity/Fragment is destroyed
- [ ] Verify resources are properly cleaned up
- [ ] Test for memory leaks

---

## Troubleshooting

### Common Issues

1. **Certificate creation fails**
   - Verify your access token is valid
   - Check network connectivity
   - Ensure all required configuration parameters are provided

2. **Tracking not working**
   - Ensure `startTracking()` is called after certificate creation
   - Verify form elements have proper `TFElementRole` modifiers
   - Check that the activity context is valid

3. **Screenshots not captured**
   - Ensure tracking is active when screenshots are needed
   - Check that the activity has a valid view hierarchy
   - Verify storage permissions if needed
   - Ensure activity is in visible state
   - Check network connectivity for upload

4. **Sensitive fields not masked**
   - Ensure `.sensitive()` modifier is applied to sensitive fields
   - Verify the field is properly registered with TrustedForm
   - Check that tracking is active when field is marked sensitive

5. **Certificate creation fails**
   - Verify access token is valid and has proper permissions
   - Check network connectivity
   - Ensure all configuration parameters are correct
   - Verify application context is available

6. **Tracking stops unexpectedly**
   - Check for activity lifecycle issues
   - Verify certificate is still valid
   - Ensure no other tracking session is interfering
   - Check for memory pressure or system resource issues

### React Native Issues

7. **`NO_ACTIVITY` when starting tracking**
   - `startTracking` needs a foreground Activity; call it after the app is mounted, not from module init

8. **`NO_CERTIFICATE` on start/stop/submit**
   - The native module keeps certificates in memory; recreate the certificate after a reload or process death

9. **Native component not found (`TrustedFormTextField` is undefined)**
   - Confirm `TrustedFormPackage` is added to the package list and the manager's `getName()` matches the string in `requireNativeComponent`

10. **Interactions not recorded on a roled view**
    - The role is only applied once `submissionId` and `label` are set — verify both props are passed
    - Confirm `updateTrustedFormRole()` runs from `onAfterUpdateTransaction`

11. **Submit press does not reach JS**
    - Pass the handler through the `onClick` parameter of `setTrustedFormRole` and export `topSubmit` via `getExportedCustomDirectEventTypeConstants`

12. **Typing drops characters, or a formatted field mangles input**
    - The `value` prop is being applied from a stale render — see [Controlled values](#controlled-values-and-the-staleness-race). Use `useTrustedFormField` so `mostRecentEventCount` is echoed back and stale renders are ignored

13. **The form renders blank, or a field is invisible**
    - Yoga does not measure native view content; give every roled view an explicit height and measure the consent text — see [Native views need explicit heights](#native-views-need-explicit-heights)

14. **Interactions are recorded more than once, or focus handlers run repeatedly**
    - The role is being re-applied on every prop update, stacking the listeners the SDK wraps. Cache a role key and early-return when it has not changed

---

## API Reference

### TrustedForm Configuration

```kotlin
TrustedForm.configure(
    appId: String,           // Your application ID
    apiUrl: String,          // TrustedForm API URL
    certUrl: String,         // TrustedForm certificate URL
    accessToken: String,     // Your access token
    application: Application // Android Application instance
)
```

### Certificate Management

```kotlin
// Create a certificate
TrustedForm.default.createCertificate { result ->
    when (result) {
        is TrustedResource.Success -> { /* Handle success */ }
        is TrustedResource.Error -> { /* Handle error */ }
    }
}

// Start tracking
TrustedForm.default.startTracking(certificate: Certificate, activity: Activity)

// Stop tracking
TrustedForm.default.stopTracking(certificate: Certificate?, activity: Activity)

// Submit a form without a roled submit button
TrustedForm.default.submitForm(submissionId: String, title: String = "Submit", elementId: String = "submit")

// Track a toggle that is not a roled view
TrustedForm.default.trackToggleInput(
    submissionId: String,
    label: String,
    isOn: Boolean,
    roleType: String,
    index: Int? = null
)
```

### Element Roles

```kotlin
// Text input fields
TFElementRole.ConsentTrackedText(submissionId: String, label: String)

// Checkboxes and toggles
TFElementRole.ConsentTrackedInput(submissionId: String, label: String, index: Int? = null)

// Consent language
TFElementRole.ConsentLanguage(submissionId: String, index: Int? = null)

// Submit buttons
TFElementRole.Submit(submissionId: String, label: String, index: Int? = null)

// Advertiser consent
TFElementRole.ConsentOptedAdvertiserInput(submissionId: String, label: String, index: Int? = null)
```

### Modifiers (Jetpack Compose)

```kotlin
// Text field tracking
Modifier.trustedFormTextFieldRole(role: TFElementRole, textState: MutableState<TextFieldValue>)

// Toggle tracking
Modifier.trustedFormToggleRole(role: TFElementRole, isChecked: MutableState<Boolean>)

// Button tracking
Modifier.trustedFormButtonRole(role: TFElementRole, title: String, onClick: () -> Unit)

// Consent text tracking
Modifier.consentTextRole(role: TFElementRole)

// Sensitive field masking
Modifier.sensitive()
```

### Native Views (XML, programmatic, React Native)

```kotlin
// Assign a role; supplying onClick hands click handling to the SDK
fun View.setTrustedFormRole(role: TFElementRole, onClick: (() -> Unit)? = null)

// Read or clear the current role
var View.tfElementRole: TFElementRole?

// Sensitive field masking — set before assigning the role
var View.isSensitive: Boolean
```

### React Native Bridge

```typescript
TrustedForm.configure(config: TrustedFormConfig): void
TrustedForm.createCertificate(): Promise<string>          // resolves to certificate id
TrustedForm.startTracking(certificateId: string): Promise<boolean>
TrustedForm.stopTracking(certificateId: string): Promise<boolean>
TrustedForm.submitForm(certificateId: string, submissionId: string): Promise<boolean>
TrustedForm.trackToggleInput(options: TrackToggleInputOptions): Promise<boolean>
```

```tsx
<TrustedFormTextField
  submissionId label placeholder multiline sensitive style
  value mostRecentEventCount onTextChange />
<TrustedFormToggle
  submissionId label roleType index sensitive style
  checked mostRecentEventCount onToggleChange />
<TrustedFormConsentText submissionId text roleType label index sensitive fontSize style />
<TrustedFormSubmitButton submissionId label title sensitive onSubmit style />
```

```typescript
// Hooks that own value + event count, and measure a height for a native view
useTrustedFormField(initial?: string): {value, setValue, props}
useTrustedFormToggle(initial?: boolean): {checked, setChecked, props}
useMeasuredHeight(): {height, onLayout}
```