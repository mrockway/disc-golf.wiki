# IKEA CA Family Website API Documentation


## [Endpoints](#endpoints)
  - [Customer Signup](#customer_signup)
  - [New Customer Email Verification](#new_customer_email_verification)
  - [Customer Login](#customer_login)
  - [Customer Update](#customer_update)
  - [Forgot Password Request](#forgot_password_request)
  - [Forgot Password Handling](#forgot_password_handling)
  - [Customer Logout](#customer_logout)


## [Payload Validation](#payloadvalidation)

---

#### Endpoints
<a name="endpoints"></a>
**_Overall Notes/Assumptions:_**

1. Request and response payload are to be in `JSON` format
2. All data in the request body will be sent in plain text
3. Email address is a unique value across all IKEA CA customers

**Customer Signup**
<a name="customer_signup"></a>

POST: `/family/create`

**_Description:_** Create a new customer record using passed values.  A triggered email will be sent to the customer containing a "Verify Email" link.

**_Sample Payload:_**
```json
{
  "email": "example@mail.com",
  "password": "password",
  "first_name": "John", 
  "last_name": "Doe",
  "postal_code": "H4T-1M8",
  "preferred_store": "1234",
  "email_opt_in": "true",
  "terms_conditions": "true",
  "security_question": "Name of first pet?",
  "security_answer": "Lassie"
}
```
**_Return value:_**
_Errors will be a comma separated string of error messages_
```json

Success
{
  "success": true
}

Failure
{
  "success": false,
  "errors": "Email has already been taken, Password is too short (minimum is 8 characters)"
}

```
**_Notes/Assumptions:_**
1. N/A

---

**_New Customer Email Verification_**
<a name="new_customer_email_verification"></a>

GET: `/verify_email?confirmation_token=CONFIRMATION-TOKEN-HERE`

**_Description:_** The IKEA Family "Verify Email" view will make a request to this route. Upon successful verification the `verified_email` column on the customer will be set to `true`.

**_Return values:_**
```json
Success - status: 200
{
  // Complete customer record expect for password and validation_token
}

Error - status: 422
{
  error: "Customer not found"
}
```

**_Notes/Assumptions:_**
1. The confirmation token will not have an expiration date/time and is valid until used by the customer.

---

**_Customer Login_**

POST: `/family/login`

**_Description:_** Authenticates customer using email and password.

**_Payload:_**
```json
{
  "email": "example@mail.com",
  "password": "password"
}
```

**_Return values:_**
```json
Success - status: 200
{
  // Complete customer record expect for password and validation_token
}

Error - status: 422
{
  error: "Invalid email or password"
}
```

---

**_Customer Update_**

PUT: `/family/update`

**_Description:_** Handles updates to customer and address information.

**_Payload:_**
```json
{
  "email": "example@mail.com",
  "password": "password",
  "first_name": "John", 
  "last_name": "Doe",
  "postal_code": "H4T-1M8",
  "preferred_store": "1234",
  "email_opt_in": "true",
  "terms_conditions": "true",
  "security_question": "Name of first pet?",
  "security_answer": "Lassie"
}
```

**_Return values:_**

 - Success: 
 - Error:

**_Questions:_**

1. Will passwords be sent as plain text or encrypted?

**_Forgot Password Request_**

---

POST: `/reset_password`

**_Description:_** This happens when customer submit email address; not seen in Wireframes, but this must have for customer to request resetting password

**_Payload:_**
```json
{
  "email": "example@mail.com"
}
```

**_Return values:_**

 - Success: 
 - Error:

**_Questions:_**
 
**_Forgot Password Handling_**

---

GET: `/reset_pasword?confirmation_token=CONFIRMATION-TOKEN-HERE`

**_Description:_** This happens when customer click the Reset Password link in the email, we then sign customer in and redirect to Create New Password page

---

**_Customer Logout_**

POST: `/family/logout`

**_Questions_**
1. Should Pierry handle anything upon customer log out?

---

#### Payload Validation
<a name="payloadvalidation"></a>
Use HMAC-SHA256 to encrypt specific attributes of the payload, Base64 encode, and send as a string in the headers

Example: Customer Signup Endpoint
**_Payload:_**
```json
{
  "email": "example@email.com",
  "first_name": "John",
  "last_name": "Doe",
  "password": "****"
}
```

IKEA Family side
shared_key = "example-key"
values = {{first_name}}{{email}}
encrypted_value = HMAC-SHA256 (shared_key,  values)
Base64(encrypted_value)

Pierry Side
shared_key = "example-key"
values = {{first_name}}{{email}}
encrypted_value = HMAC-SHA256 (shared_key,  values)
Base64(encrypted_value)
Compare passed value with generated value

