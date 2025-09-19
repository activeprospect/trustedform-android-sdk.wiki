# TrustedForm Certify Mobile SDK - Quick Start Guide

The TrustedForm Certify Mobile SDK is designed to provide documentation of lead generation events that can be used to show evidence of prior express written consent given by consumers who desire to receive marketing communications. Following the instructions below will create a TrustedForm certificate that can be retained for your own records and/or distributed to lead buyers. The example code provided is a template to help you get started. It should be adapted to align with the specific requirements for your business and setup of your mobile application.

The Android version supports Jetpack Compose, offering seamless integration for lead publishers to certify leads generated from their mobile applications.

After you have created certificates, use TrustedForm Retain to access and store it in your ActiveProspect account.

---

## Installation

### 1. GitHub Package Registry Setup

Add the GitHub Package Registry to your project's root `build.gradle`:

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
    implementation "active-prospect:trusted-form:0.5.0"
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

### 6. Add Screenshots to Certificates

The SDK automatically captures screenshots during form interactions, but you can also manually trigger screenshot capture:

```kotlin
// Manual screenshot capture
certificate?.let { cert ->
    TrustedForm.default.addScreenshotTo(cert)
}
```

#### Screenshot Requirements

**Prerequisites for Screenshot Capture:**
- Tracking must be active (`startTracking()` called)
- Valid Activity context with view hierarchy
- Activity must be in a visible state
- Sufficient storage space for screenshot files

**When screenshots are automatically captured:**
- When tracking starts (`startTracking()`)
- When tracking stops (`stopTracking()`)
- When manually triggered (`addScreenshotTo()`)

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

**Manual Screenshot Capture:**
```kotlin
// Capture screenshot on specific user action
fun onFormFieldChanged() {
    certificate?.let { cert ->
        TrustedForm.default.addScreenshotTo(cert)
    }
}

// Capture screenshot before form submission
fun onSubmitForm() {
    certificate?.let { cert ->
        TrustedForm.default.addScreenshotTo(cert)
    }
    // Proceed with form submission
}

// Capture screenshot on important form milestones
fun onFormStepComplete() {
    certificate?.let { cert ->
        TrustedForm.default.addScreenshotTo(cert)
    }
}
```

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
        super.onViewCreated(view: savedInstanceState)
        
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

## Best Practices

1. **Always start tracking before displaying forms** - Ensure tracking is active before users interact with form elements
2. **Stop tracking when forms are submitted or dismissed** - Clean up resources to prevent memory leaks
3. **Use appropriate element roles** - Choose the correct `TFElementRole` type for each form component
4. **Mark sensitive fields appropriately** - Use `.sensitive()` modifier for fields containing PII
5. **Maintain unique submission IDs** - Use different submission IDs for different forms or form steps
6. **Handle errors gracefully** - Always handle `TrustedResource.Error` cases
7. **Clean up resources** - Stop tracking in `onDestroy()` or `onDestroyView()`
8. **Test thoroughly** - Verify that all form interactions are properly tracked
9. **Use meaningful labels** - Provide descriptive labels for better certificate documentation
10. **Consider form state** - Track form state changes and user interactions comprehensively

## Implementation Checklist

### Before You Start
- [ ] TrustedForm SDK is properly configured in Application class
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

### Debug Logging

Enable debug logging to troubleshoot issues:

```kotlin
// Add to your Application class
if (BuildConfig.DEBUG) {
    Timber.plant(Timber.DebugTree())
}
```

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

// Add screenshot
TrustedForm.default.addScreenshotTo(certificate: Certificate)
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

### Modifiers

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

---

## Support

For additional support and documentation, visit the [TrustedForm Developer Portal](https://developer.trustedform.com) or contact ActiveProspect support.
