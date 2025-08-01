# Digits Plugin Hooks Documentation

This document provides a comprehensive list of all hooks (actions and filters) available in the Digits plugin for developers and users who want to extend or customize the plugin functionality.

## Table of Contents

1. [Actions](#actions)
2. [Filters](#filters)
3. [Usage Examples](#usage-examples)

---

## Actions

### User Management Actions

#### `digits_user_created`
**Location:** `includes/process_user.php:488`, `includes/forms/handler/UserRegistration.php:408`
**Description:** Fired when a new user is successfully created through the Digits registration process.
**Parameters:**
- `$user_id` (int) - The ID of the newly created user

**Example:**
```php
add_action('digits_user_created', function($user_id) {
    // Send welcome email
    // Update user meta
    // Log user creation
});
```

#### `digits_login_user_not_found`
**Location:** `includes/forms/handler/DigitsFormHandler.php:344`
**Description:** Fired when a user attempts to login but the user account doesn't exist.
**Parameters:**
- `$login_type` (string) - The type of login attempt (email, mobile, etc.)

**Example:**
```php
add_action('digits_login_user_not_found', function($login_type) {
    // Log failed login attempt
    // Send notification to admin
});
```

### Form and UI Actions

#### `digits_custom_form`
**Location:** `digit.php:691,1399`, `includes/forms_shortcode.php:106`
**Description:** Fired to allow custom form rendering or modifications.
**Parameters:** None

**Example:**
```php
add_action('digits_custom_form', function() {
    // Add custom form elements
    // Modify form structure
});
```

#### `digits_custom_css`
**Location:** `includes/forms.php:841`
**Description:** Fired to allow custom CSS injection for forms.
**Parameters:** None

**Example:**
```php
add_action('digits_custom_css', function() {
    echo '<style>.digits-form { background: #f0f0f0; }</style>';
});
```

#### `digits_render_custom_form`
**Location:** `includes/forms/render.php:175`
**Description:** Fired when rendering custom forms.
**Parameters:**
- `$details` (array) - Form details and configuration

**Example:**
```php
add_action('digits_render_custom_form', function($details) {
    // Custom form rendering logic
});
```

#### `digits_box_wrapper`
**Location:** `includes/forms/render.php:201`
**Description:** Fired for form box wrapper customization.
**Parameters:**
- `$style` (string) - The style configuration

**Example:**
```php
add_action('digits_box_wrapper', function($style) {
    // Custom wrapper styling
});
```

### Admin Actions

#### `digits_register_menu`
**Location:** `admin/settings.php:31`
**Description:** Fired to register custom admin menu items.
**Parameters:** None

**Example:**
```php
add_action('digits_register_menu', function() {
    // Add custom admin menu
});
```

#### `digits_settings_page`
**Location:** `admin/settings.php:388`
**Description:** Fired on the settings page to add custom content.
**Parameters:**
- `$active_tab` (string) - The currently active tab

**Example:**
```php
add_action('digits_settings_page', function($active_tab) {
    // Add custom settings content
});
```

#### `digits_setting_modal`
**Location:** `admin/settings.php:391`
**Description:** Fired to add custom modal content in settings.
**Parameters:** None

**Example:**
```php
add_action('digits_setting_modal', function() {
    // Add custom modal content
});
```

#### `digits_save_settings_data`
**Location:** `admin/includes/functions.php:31`
**Description:** Fired when settings are saved.
**Parameters:** None

**Example:**
```php
add_action('digits_save_settings_data', function() {
    // Process custom settings
});
```

#### `digits_admin_user_flow`
**Location:** `admin/includes/tabs/2fa.php:171`
**Description:** Fired in admin user flow settings.
**Parameters:** None

**Example:**
```php
add_action('digits_admin_user_flow', function() {
    // Custom admin user flow logic
});
```

#### `digits_api_settings`
**Location:** `admin/includes/api_settings.php:959`
**Description:** Fired in API settings section.
**Parameters:** None

**Example:**
```php
add_action('digits_api_settings', function() {
    // Custom API settings
});
```

### Custom Field Actions

#### `dig_cf_add_new_btn`
**Location:** `admin/includes/tabs/signup.php:232`
**Description:** Fired to add custom field buttons.
**Parameters:** None

**Example:**
```php
add_action('dig_cf_add_new_btn', function() {
    // Add custom field button
});
```

#### `after_dig_custom_section`
**Location:** `admin/includes/tabs/signup.php:239`
**Description:** Fired after custom field sections.
**Parameters:**
- `$default_fields` (array) - Default registration fields
- `$reg_custom_fields` (array) - Custom registration fields

**Example:**
```php
add_action('after_dig_custom_section', function($default_fields, $reg_custom_fields) {
    // Custom field section logic
});
```

#### `dig_custom_fields_list`
**Location:** `admin/includes/tabs/signup.php:286`
**Description:** Fired to display custom fields list.
**Parameters:** None

**Example:**
```php
add_action('dig_custom_fields_list', function() {
    // Custom fields list display
});
```

#### `dig_custom_preset_fields_list`
**Location:** `admin/includes/tabs/signup.php:299`
**Description:** Fired to display preset fields list.
**Parameters:** None

**Example:**
```php
add_action('dig_custom_preset_fields_list', function() {
    // Preset fields list display
});
```

#### `dig_custom_fields_label_desc`
**Location:** `admin/includes/tabs/signup.php:321`
**Description:** Fired for custom field label descriptions.
**Parameters:** None

**Example:**
```php
add_action('dig_custom_fields_label_desc', function() {
    // Custom field label descriptions
});
```

#### `dig_custom_fields_options`
**Location:** `admin/includes/tabs/signup.php:409`
**Description:** Fired for custom field options.
**Parameters:** None

**Example:**
```php
add_action('dig_custom_fields_options', function() {
    // Custom field options
});
```

### System Actions

#### `digits_activation_hooks`
**Location:** `digit.php:967`
**Description:** Fired during plugin activation.
**Parameters:** None

**Example:**
```php
add_action('digits_activation_hooks', function() {
    // Plugin activation tasks
});
```

#### `digits_create_database`
**Location:** `includes/update.php:94`
**Description:** Fired to create database tables.
**Parameters:** None

**Example:**
```php
add_action('digits_create_database', function() {
    // Database creation logic
});
```

#### `digits_page_ini`
**Location:** `digit.php:1216`
**Description:** Fired on page initialization.
**Parameters:** None

**Example:**
```php
add_action('digits_page_ini', function() {
    // Page initialization logic
});
```

#### `digits_cron`
**Location:** `cron.php:18`
**Description:** Fired during cron job execution.
**Parameters:** None

**Example:**
```php
add_action('digits_cron', function() {
    // Cron job tasks
});
```

#### `dig_field_type_{$type}`
**Location:** `digit.php:1922`
**Description:** Fired for specific field types.
**Parameters:** None

**Example:**
```php
add_action('dig_field_type_text', function() {
    // Text field specific logic
});
```

---

## Filters

### User Management Filters

#### `digits_validate_email`
**Location:** `digit.php:459`, `includes/process_user.php:195`, `includes/woocommerce-registration.php:491`, `includes/register.php:553`, `includes/login.php:365`, `includes/forms/handler/UserRegistration.php:150,457`
**Description:** Filter to validate email addresses during registration and login.
**Parameters:**
- `$validation_error` (WP_Error) - Current validation error object
- `$email` (string) - Email address to validate

**Example:**
```php
add_filter('digits_validate_email', function($validation_error, $email) {
    // Custom email validation logic
    return $validation_error;
}, 10, 2);
```

#### `digits_username`
**Location:** `includes/woocommerce-registration.php:535`, `includes/process_user.php:250`, `includes/register.php:490`
**Description:** Filter to modify username generation.
**Parameters:** None

**Example:**
```php
add_filter('digits_username', function() {
    return 'custom_username';
});
```

#### `digits_registration_default_fields`
**Location:** `includes/process_user.php:59`, `includes/forms/handler/UserRegistration.php:44`
**Description:** Filter to modify default registration fields.
**Parameters:**
- `$fields` (array) - Default registration fields

**Example:**
```php
add_filter('digits_registration_default_fields', function($fields) {
    // Modify registration fields
    return $fields;
});
```

#### `digits_registration_fields`
**Location:** `includes/process_user.php:317`
**Description:** Filter to modify registration fields.
**Parameters:**
- `$reg_custom_fields` (array) - Registration custom fields

**Example:**
```php
add_filter('digits_registration_fields', function($reg_custom_fields) {
    // Modify registration fields
    return $reg_custom_fields;
});
```

#### `digits_registration_errors`
**Location:** `includes/process_user.php:397,429,445`, `includes/forms/handler/UserRegistration.php:317`
**Description:** Filter to modify registration validation errors.
**Parameters:**
- `$validation_error` (WP_Error) - Validation error object
- `$username` (string) - Username
- `$email` (string) - Email address

**Example:**
```php
add_filter('digits_registration_errors', function($validation_error, $username, $email) {
    // Custom validation logic
    return $validation_error;
}, 10, 3);
```

#### `digits_register_user_role`
**Location:** `includes/process_user.php:462`, `includes/forms/handler/UserRegistration.php:380`
**Description:** Filter to modify default user role during registration.
**Parameters:**
- `$defaultuserrole` (string) - Default user role

**Example:**
```php
add_filter('digits_register_user_role', function($defaultuserrole) {
    return 'custom_role';
});
```

#### `digits_register_redirect`
**Location:** `includes/process_user.php:512`, `includes/forms/handler/UserRegistration.php:418`
**Description:** Filter to modify registration redirect URL.
**Parameters:**
- `$redirect_url` (string) - Redirect URL

**Example:**
```php
add_filter('digits_register_redirect', function($redirect_url) {
    return home_url('/custom-page');
});
```

#### `digits_user_created_response`
**Location:** `includes/process_user.php:522`, `includes/forms/handler/UserRegistration.php:429`
**Description:** Filter to modify user creation response.
**Parameters:**
- `$data` (array) - Response data
- `$user_id` (int) - User ID

**Example:**
```php
add_filter('digits_user_created_response', function($data, $user_id) {
    // Modify response data
    return $data;
}, 10, 2);
```

#### `digits_login_redirect`
**Location:** `includes/process_user.php:746`, `includes/forms/handler/DigitsFormHandler.php:817`, `includes/login.php:175,697`
**Description:** Filter to modify login redirect URL.
**Parameters:**
- `$redirect_url` (string) - Redirect URL

**Example:**
```php
add_filter('digits_login_redirect', function($redirect_url) {
    return home_url('/dashboard');
});
```

#### `digits_forgot_redirect`
**Location:** `includes/process_user.php:1044`
**Description:** Filter to modify forgot password redirect URL.
**Parameters:**
- `$redirect_url` (string) - Redirect URL

**Example:**
```php
add_filter('digits_forgot_redirect', function($redirect_url) {
    return home_url('/password-reset');
});
```

#### `digits_check_user_login`
**Location:** `includes/forms/handler/DigitsFormHandler.php:349`, `includes/login.php:435`
**Description:** Filter to check user login validation.
**Parameters:**
- `$validate_user` (WP_Error) - Validation error object
- `$user` (WP_User) - User object

**Example:**
```php
add_filter('digits_check_user_login', function($validate_user, $user) {
    // Custom login validation
    return $validate_user;
}, 10, 2);
```

#### `digits_check_user_forgotpass`
**Location:** `includes/forms/handler/DigitsFormHandler.php:969`, `includes/login.php:437`
**Description:** Filter to check user forgot password validation.
**Parameters:**
- `$validate_user` (WP_Error) - Validation error object
- `$user` (WP_User) - User object

**Example:**
```php
add_filter('digits_check_user_forgotpass', function($validate_user, $user) {
    // Custom forgot password validation
    return $validate_user;
}, 10, 2);
```

### Form and UI Filters

#### `digits_modal_class_digits_native`
**Location:** `digit.php:537,634,1279`
**Description:** Filter to modify modal CSS classes.
**Parameters:**
- `$classes` (array) - Array of CSS classes

**Example:**
```php
add_filter('digits_modal_class_digits_native', function($classes) {
    $classes[] = 'custom-modal-class';
    return $classes;
});
```

#### `digits_page_url`
**Location:** `digit.php:794`, `includes/frontend_editor.php:104`, `includes/wcs.php:215`
**Description:** Filter to modify page URLs.
**Parameters:**
- `$url` (string) - URL
- `$current_url` (string) - Current URL
- `$form_type` (string) - Form type

**Example:**
```php
add_filter('digits_page_url', function($url, $current_url, $form_type) {
    // Modify URL based on form type
    return $url;
}, 10, 3);
```

#### `dig_hide_forms`
**Location:** `digit.php:685,1393`, `includes/forms_shortcode.php:102`, `includes/forms/render.php:43`
**Description:** Filter to hide forms.
**Parameters:**
- `$hide` (int) - Hide flag (0 or 1)

**Example:**
```php
add_filter('dig_hide_forms', function($hide) {
    // Custom logic to hide forms
    return 1;
});
```

#### `digits_login_fields`
**Location:** `digit.php:2524`, `includes/forms.php:172`
**Description:** Filter to modify login fields.
**Parameters:**
- `$dig_login_fields` (array) - Login fields configuration
- `$values` (array) - Additional values

**Example:**
```php
add_filter('digits_login_fields', function($dig_login_fields, $values) {
    // Modify login fields
    return $dig_login_fields;
}, 10, 2);
```

#### `digits_addon`
**Location:** `digit.php:2338`, `admin/includes/functions.php:1091`, `admin/includes/api_settings.php:1008,1080`
**Description:** Filter to add custom addons.
**Parameters:**
- `$list` (array) - Addon list

**Example:**
```php
add_filter('digits_addon', function($list) {
    $list[] = 'custom_addon';
    return $list;
});
```

### Custom Field Filters

#### `dig_update_reg_field`
**Location:** `digit.php:1502`
**Description:** Filter to update registration field values.
**Parameters:**
- `$e_value` (mixed) - Field value
- `$type` (string) - Field type
- `$values` (array) - Field values
- `$user_id` (int) - User ID

**Example:**
```php
add_filter('dig_update_reg_field', function($e_value, $type, $values, $user_id) {
    // Update field value
    return $e_value;
}, 10, 4);
```

#### `dig_validate_reg_field`
**Location:** `digit.php:1635`
**Description:** Filter to validate registration field values.
**Parameters:**
- `$e_value` (mixed) - Field value
- `$type` (string) - Field type
- `$values` (array) - Field values
- `$post_index` (string) - Post index

**Example:**
```php
add_filter('dig_validate_reg_field', function($e_value, $type, $values, $post_index) {
    // Validate field value
    return $e_value;
}, 10, 4);
```

#### `dig_require_field`
**Location:** `digit.php:1678`
**Description:** Filter to make fields required.
**Parameters:**
- `$continue` (bool) - Continue flag
- `$values` (array) - Field values

**Example:**
```php
add_filter('dig_require_field', function($continue, $values) {
    // Make field required
    return true;
}, 10, 2);
```

#### `dig_show_field_to_loggedin_user`
**Location:** `digit.php:1765`
**Description:** Filter to show/hide fields for logged-in users.
**Parameters:**
- `$hide` (bool) - Hide flag
- `$type` (string) - Field type
- `$meta_key` (string) - Meta key

**Example:**
```php
add_filter('dig_show_field_to_loggedin_user', function($hide, $type, $meta_key) {
    // Show/hide field for logged-in users
    return false;
}, 10, 3);
```

#### `dig_all_custom_fields`
**Location:** `digit.php:2460`
**Description:** Filter to modify all custom fields.
**Parameters:**
- `$fields` (array) - All custom fields

**Example:**
```php
add_filter('dig_all_custom_fields', function($fields) {
    // Modify all custom fields
    return $fields;
});
```

### SMS and Gateway Filters

#### `digits_sms_gateways`
**Location:** `admin/includes/api_settings.php:659`, `admin/includes/gateway_functions.php:23`
**Description:** Filter to modify SMS gateways list.
**Parameters:**
- `$smsgateways` (array) - SMS gateways list

**Example:**
```php
add_filter('digits_sms_gateways', function($smsgateways) {
    // Add custom SMS gateway
    $smsgateways['custom'] = 'Custom Gateway';
    return $smsgateways;
});
```

#### `digits_group_gateways_list`
**Location:** `admin/includes/api_settings.php:1011`, `admin/includes/gateway_functions.php:22`
**Description:** Filter to modify grouped gateways list.
**Parameters:**
- `$smsgateways` (array) - SMS gateways list

**Example:**
```php
add_filter('digits_group_gateways_list', function($smsgateways) {
    // Group gateways
    return $smsgateways;
});
```

#### `digits_email_gateways`
**Location:** `admin/includes/email_gateways.php:36`
**Description:** Filter to modify email gateways list.
**Parameters:**
- `$gateways` (array) - Email gateways list

**Example:**
```php
add_filter('digits_email_gateways', function($gateways) {
    // Add custom email gateway
    $gateways['custom'] = 'Custom Email Gateway';
    return $gateways;
});
```

#### `digit_gateway_check`
**Location:** `includes/wcs.php:520`
**Description:** Filter to check gateway availability.
**Parameters:**
- `$isEnabled` (bool) - Gateway enabled status
- `$gatewayCode` (string) - Gateway code

**Example:**
```php
add_filter('digit_gateway_check', function($isEnabled, $gatewayCode) {
    // Check gateway availability
    return $isEnabled;
}, 10, 2);
```

#### `digit_gateway_to_use`
**Location:** `includes/wcs.php:533`
**Description:** Filter to determine which gateway to use.
**Parameters:**
- `$gatewayToUse` (string) - Gateway to use
- `$countrycode` (string) - Country code

**Example:**
```php
add_filter('digit_gateway_to_use', function($gatewayToUse, $countrycode) {
    // Determine gateway based on country
    return $gatewayToUse;
}, 10, 2);
```

### Email Filters

#### `digits_email_subject`
**Location:** `includes/forms/email_handler.php:124`
**Description:** Filter to modify email subject.
**Parameters:**
- `$subject` (string) - Email subject
- `$placeholder_values` (array) - Placeholder values

**Example:**
```php
add_filter('digits_email_subject', function($subject, $placeholder_values) {
    // Modify email subject
    return $subject;
}, 10, 2);
```

#### `digits_email_placeholders`
**Location:** `includes/forms/email_handler.php:126`
**Description:** Filter to modify email placeholders.
**Parameters:**
- `$placeholder_values` (array) - Placeholder values
- `$type` (string) - Email type
- `$user` (WP_User) - User object

**Example:**
```php
add_filter('digits_email_placeholders', function($placeholder_values, $type, $user) {
    // Modify email placeholders
    return $placeholder_values;
}, 10, 3);
```

### Debug and Development Filters

#### `digits_debug`
**Location:** `includes/edit_number.php:80`, `includes/gateways.php:77`
**Description:** Filter to enable/disable debug mode.
**Parameters:**
- `$debug` (bool) - Debug flag

**Example:**
```php
add_filter('digits_debug', function($debug) {
    // Enable debug mode
    return true;
});
```

### Admin Filters

#### `digits_admin_addon_tab`
**Location:** `admin/settings.php:726`
**Description:** Filter to modify admin addon tabs.
**Parameters:**
- `$addons_tab` (array) - Addon tabs

**Example:**
```php
add_filter('digits_admin_addon_tab', function($addons_tab) {
    // Modify admin addon tabs
    return $addons_tab;
});
```

---

## Usage Examples

### Example 1: Custom User Role Assignment
```php
// Assign a custom role to new users
add_filter('digits_register_user_role', function($defaultuserrole) {
    return 'premium_member';
});
```

### Example 2: Custom Registration Redirect
```php
// Redirect users to a custom page after registration
add_filter('digits_register_redirect', function($redirect_url) {
    return home_url('/welcome-page');
});
```

### Example 3: Custom Email Validation
```php
// Add custom email validation rules
add_filter('digits_validate_email', function($validation_error, $email) {
    if (strpos($email, 'spam.com') !== false) {
        $validation_error->add('invalid_email', 'This email domain is not allowed.');
    }
    return $validation_error;
}, 10, 2);
```

### Example 4: Custom SMS Gateway
```php
// Add a custom SMS gateway
add_filter('digits_sms_gateways', function($smsgateways) {
    $smsgateways['my_custom_gateway'] = 'My Custom SMS Gateway';
    return $smsgateways;
});
```

### Example 5: Custom Form Styling
```php
// Add custom CSS to forms
add_action('digits_custom_css', function() {
    echo '<style>
        .digits-form {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 15px;
            padding: 30px;
        }
        .digits-form input {
            border-radius: 8px;
            border: 2px solid #e1e5e9;
        }
    </style>';
});
```

### Example 6: Custom User Creation Hook
```php
// Perform actions when a user is created
add_action('digits_user_created', function($user_id) {
    // Send welcome email
    $user = get_user_by('id', $user_id);
    wp_mail($user->user_email, 'Welcome!', 'Thank you for registering with us.');
    
    // Add user to mailing list
    // Update user meta
    update_user_meta($user_id, 'registration_date', current_time('mysql'));
});
```

### Example 7: Custom Login Validation
```php
// Add custom login validation
add_filter('digits_check_user_login', function($validate_user, $user) {
    // Check if user account is active
    $account_status = get_user_meta($user->ID, 'account_status', true);
    if ($account_status === 'suspended') {
        $validate_user->add('account_suspended', 'Your account has been suspended.');
    }
    return $validate_user;
}, 10, 2);
```

---

## Notes

1. **Priority**: All hooks use the default priority of 10 unless specified otherwise.
2. **Parameters**: Always check the number of parameters your callback function accepts matches the hook definition.
3. **Return Values**: For filters, always return the modified value. For actions, no return value is needed.
4. **Testing**: Test your custom hooks thoroughly in a development environment before deploying to production.
5. **Compatibility**: These hooks are specific to the Digits plugin version 8.3.2.3. Check for updates and changes in newer versions.

---

## Support

For questions about these hooks or the Digits plugin, please refer to:
- Plugin documentation
- WordPress developer resources
- Plugin support forums

---

*This documentation was generated based on the Digits plugin codebase analysis. For the most up-to-date information, please refer to the official plugin documentation.* 