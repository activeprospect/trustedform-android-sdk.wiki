
# TrustedForm Android Mobile SDK - Quick Start Guide

## Installation

### 1. GitHub Package Registry Setup
Add the GitHub Package Registry to your project's root `build.gradle`:

```groovy
allprojects {
    repositories {
        // ... other repositories
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/activeprospect/trustedform-android")
            credentials {
                username = project.findProperty("GITHUB_USERNAME") ?: System.getenv("GITHUB_USERNAME")
                password = project.findProperty("GITHUB_TOKEN") ?: System.getenv("GITHUB_TOKEN")
            }
        }
    }
}
```

### 2. Generate a Personal Access Token
1. Go to **GitHub Settings → Developer Settings → Personal Access Tokens**.
2. Generate a new token with `read:packages` scope.
3. Save the token securely.

### 3. Update Application Module's `build.gradle`
Add the TrustedForm SDK dependency to your app's `build.gradle`:

```groovy
dependencies {
    implementation "com.activeprospect.trusted-form-compose:0.3.0-SNAPSHOT"
}
```

---

## Implementation

### 4. Configure TrustedForm SDK
Create an `Application` class and configure TrustedForm:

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

### 5. Create a Certificate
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
        }
    }
}
```

### 6. Initialize Form Tracking
When your form `activity`/`fragment` is created:

```kotlin
class YourFormActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // Start tracking when certificate is created
        TrustedForm.default.createCertificate { result ->
            if (result is TrustedResource.Success) {
                TrustedForm.default.startTracking(result.data, this)
            }
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        // Stop tracking when activity is destroyed
        certificate?.let { cert ->
            TrustedForm.default.stopTracking(cert, this)
        }
    }
}
```

### 7. Mark Sensitive Fields
For fields containing sensitive information (e.g., SSN, credit card numbers):

```kotlin
@Composable
fun SensitiveTextField(value: String, onValueChange: (String) -> Unit) {
    TextField(
        value = value,
        onValueChange = onValueChange,
        modifier = Modifier.sensitive()
    )
}
```

---

## Full Form Example with TrustedFormModifiers

```kotlin
@Composable
fun TrustedFormExample(
    name: MutableState<TextFieldValue>,
    isAgreed: MutableState<Boolean>,
    onSubmit: () -> Unit
) {
    Column(modifier = Modifier.padding(16.dp)) {
        // Text Field
        TextField(
            value = name.value,
            onValueChange = { name.value = it },
            modifier = Modifier.trustedFormTextFieldRole(
                role = TFElementRole.Input(
                    elementId = "name-input",
                    certificateLabel = "name",
                    submissionId = "form-1"
                )
            )
        )

        // Consent Text
        Text(
            text = "I agree to the terms and conditions",
            modifier = Modifier.consentTextRole(
                role = TFElementRole.ConsentLanguage(
                    elementId = "consent-text",
                    certificateLabel = "consent",
                    submissionId = "form-1"
                ),
                text = "I agree to the terms and conditions"
            )
        )

        // Checkbox
        Checkbox(
            checked = isAgreed.value,
            onCheckedChange = { isAgreed.value = it },
            modifier = Modifier.trustedFormToggleRole(
                role = TFElementRole.Toggle(
                    elementId = "agree-checkbox",
                    certificateLabel = "agreement",
                    submissionId = "form-1"
                ),
                isChecked = isAgreed
            )
        )

        // Submit Button
        // Note: Using Box instead of Button due to onClick handler conflicts
        Box(
            modifier = Modifier
                .trustedFormButtonRole(
                    role = TFElementRole.Submit(
                        elementId = "submit-button",
                        certificateLabel = "submit",
                        submissionId = "form-1"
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

**Important Note**: When using `trustedFormButtonRole`, you must use a `Box` instead of a `Button` component. This is because the TrustedForm modifier provides its own `onClick` handler that conflicts with the `Button` component's native `onClick`. The `Box` approach ensures proper tracking of button interactions while maintaining the desired functionality.

---

## TrustedForm Modifiers Implementation Documentation

### **Base Modifier: `trustedFormRole`**

Establishes TrustedForm role tracking for any UI element. Initializes tracking and handles the element's first appearance.

- **Parameters**:
  - `role`: `TFElementRole` defining the element's purpose in form tracking.
  - `onAppear`: Callback triggered when the element first appears (optional).

- **Usage**:
  ```kotlin
  Modifier.trustedFormRole(role = TFElementRole.Submit("submit-button"))
  ```

---

### **Label Modifier: `trustedFormLabelRole`**

Tracks changes in labels or text elements. Handles text changes and consent language processing.

- **Parameters**:
  - `role`: `TFElementRole` defining the label's purpose.
  - `text`: The text content to be tracked.

- **Usage**:
  ```kotlin
  Modifier.trustedFormLabelRole(
      role = TFElementRole.ConsentLanguage("consent-text"),
      text = "I agree to the terms and conditions"
  )
  ```

---

### **TextField Modifier: `trustedFormTextFieldRole`**

Tracks text input changes and field interactions for text fields.

- **Parameters**:
  - `role`: `TFElementRole` defining the text field's purpose.
  - `textState`: MutableState holding the text value.

- **Usage**:
  ```kotlin
  Modifier.trustedFormTextFieldRole(
      role = TFElementRole.Input("name-field"),
      textState = nameState
  )
  ```

---

### **Toggle Modifier: `trustedFormToggleRole`**

Tracks state changes and interactions for toggle elements like checkboxes or switches.

- **Parameters**:
  - `role`: `TFElementRole` defining the toggle's purpose.
  - `isChecked`: MutableState holding the toggle's state.

- **Usage**:
  ```kotlin
  Modifier.trustedFormToggleRole(
      role = TFElementRole.Toggle("terms-checkbox"),
      isChecked = isAgreed
  )
  ```

---

### **Button Modifier: `trustedFormButtonRole`**

Tracks button taps, coordinates, and focus changes.

- **Parameters**:
  - `role`: `TFElementRole` defining the button's purpose.
  - `title`: Display text of the button.
  - `onClick`: Callback for button tap action.

- **Usage**:
  ```kotlin
  Modifier.trustedFormButtonRole(
      role = TFElementRole.Submit("submit-button"),
      title = "Submit"
  ) {
      // Handle click
  }
  ```

---

### **Consent Text Modifier: `consentTextRole`**

Tracks consent text elements, caches content, and handles change detection.

- **Parameters**:
  - `role`: `TFElementRole` defining the consent text's purpose.
  - `text`: The consent text content to be tracked.

- **Usage**:
  ```kotlin
  Modifier.consentTextRole(
      role = TFElementRole.ConsentLanguage("consent-text"),
      text = "I agree to the terms and conditions"
  )
  ```

---

### **Sensitive Data Modifier: `sensitive`**

Marks UI elements as sensitive, ensuring they are masked in screenshots.

- **Purpose**: Tracks the position and size of the UI element for masking.

- **Usage**:
  ```kotlin
  TextField(
      value = password,
      onValueChange = { password = it },
      modifier = Modifier.sensitive()
  )
  ```
