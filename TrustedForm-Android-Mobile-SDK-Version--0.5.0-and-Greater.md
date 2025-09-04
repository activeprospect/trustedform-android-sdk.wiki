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
	1.	Go to GitHub Settings → Developer Settings → Personal Access Tokens.
	2.	Generate a new token with read:packages scope.
	3.	Save the token securely.

### 3. Add the SDK Dependency

Update your app’s build.gradle to include the TrustedForm SDK dependency:
```
dependencies {
    implementation "active-prospect:trusted-form:0.5.0"
}
```
## Implementation

### 1. Initialize the SDK

Create an Application class and configure TrustedForm:

```groovy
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

### 2. Create and Track Certificates

Create a TrustedForm certificate and start tracking user interactions:

```groovy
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

### 3. Integrate certificate creation and tracking in your activity:

```groovy
class YourFormActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate()
        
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

### 4. Add Consent Tags Using TF Element Roles

Use TFElementRole to assign specific roles to form elements for tracking consent information.

Example form implementation:

```groovy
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

### 5. Mark Sensitive Fields

Mark fields containing sensitive information to ensure they are masked in screenshots:

```groovy
@Composable
fun SensitiveTextField(value: String, onValueChange: (String) -> Unit) {
    TextField(
        value = value,
        onValueChange = onValueChange,
        modifier = Modifier.sensitive()
    )
}
```

### 6. Stop Tracking When Forms Are Submitted or Dismissed

Ensure tracking stops after form submission or dismissal to release resources:

```groovy
override fun onDestroy() {
    super.onDestroy()
    certificate?.let { cert ->
        TrustedForm.default.stopTracking(cert, this)
    }
}
```

## Best Practices
	1.	Always start tracking before displaying forms.
	2.	Stop tracking when forms are submitted or dismissed.
	3.	Use appropriate element roles for different form components.
	4.	Mark sensitive fields appropriately.
	5.	Maintain unique submission IDs for different forms.
	6.	Handle errors gracefully.
	7.	Clean up resources when forms are dismissed.
