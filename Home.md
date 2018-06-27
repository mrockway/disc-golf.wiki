# IKEA CA Family Website API Documentation


- ### [Payload Validation](#payloadvalidation)
- ### [Endpoints](#endpoints)
  - [Customer Signup](#customer_signup)
  - [New Customer Email Verification](#new_customer_email_verification)
  - [Customer Login](#customer_login)
  - [Customer Update](#customer_update)
  - [Forgot Password Request](#forgot_password_request)
  - [Forgot Password Handling](#forgot_password_handling)
  - [Reset Password Handling](#reset_password_handling)

---

## Auth & Payload Validation
<a name="payloadvalidation"></a>

**Approach:** Use HMAC-SHA256 to encrypt specific attributes of the payload, Base64 encode, and send as a string in the headers

**Values to encrypt per route**
- Customer Signup: email
- New Customer Email Verification: confirmation_token
- Customer Login: email
- Customer Update: email
- Forgot Password Request: email
- Forgot Password Handling: confirmation_token
- Reset Password Handling: email

Example: Customer Signup Endpoint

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

IKEA Family side  
```javascript
shared_key = "example-key"  
values = "example@email.com"  
encrypted_value = HMAC-SHA256(shared_key,  values)  
access_token = Base64(encrypted_value)  
HTTP Headers: {
  "Access-Token": "448eee3901240742323c845c09434c4a4b6021253ae344c931176c7ab0109293"  
}

Pierry Side  
shared_key = "example-key"  
values = "example@email.com"  
encrypted_value = HMAC-SHA256(shared_key,  values)  
access_token = Base64(encrypted_value)  
Compare passed value with generated value
```

<a name="endpoints"></a>
## Endpoints
Overall Notes/Assumptions:

- Email address is a unique value across all IKEA CA customers
- Request and response payload are to be in `JSON` format
- All data in the request body will be sent in plain text

---

<a name="customer_signup"></a>

**Customer Signup**

POST: `/family/create`

**_Description:_** Create a new customer record using passed values.  A triggered email will be sent to the customer containing a link to the IKEA Family "Verify Email" view.  The link will contain a confirmation_token.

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
  "errors": "Email has already been taken, Password is too short (minimum is 8 characters)"
}

```
**_Notes/Assumptions:_**
1. N/A

---

<a name="new_customer_email_verification"></a>

**_New Customer Email Verification_**

GET: `/verify_email?confirmation_token=CONFIRMATION-TOKEN-HERE`

**_Description:_** The IKEA Family "Verify Email" view will make a request to this route. Upon successful verification the `verified_email` column on the customer will be set to `true`.

**_Return value:_**
```json
Success - status: 200
{
  // Complete customer record expect for password and validation_token
}

Error - status: 422
{
  "error": "Customer not found"
}
```

**_Notes/Assumptions:_**
1. The confirmation token will not have an expiration date/time and is valid until used by the customer.

---

<a name="customer_login"></a>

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

**_Return value:_**
```json
Success - status: 200
{
  // Complete customer record expect for password and validation_token
}

Error - status: 422
{
  "error": "Invalid email or password"
}
```

---

<a name="customer_update"></a>

**_Customer Update_**

PUT: `/family/update`

**_Description:_** Processes updates to customer information.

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

**_Return value:_**
_Errors will be a comma separated string of messages_
```json

Success - status: 200
{
  // Complete customer record expect for password and validation_token
}

Failure - status: 422
{
  "errors": " "
}

```

---

<a name="forgot_password_request"></a>

**_Forgot Password Request_**

POST: `/reset_password`

**_Description:_** Sends a triggered email to the provided email address with a link to the "Reset Password" view on IKEA Family website.  The link will contain a confirmation_token.

**_Payload:_**
```json
{
  "email": "example@mail.com"
}
```

**_Return value:_**
_Errors will be a comma separated string of messages_
```json

Success - status: 200
{
  "success": true
}

Failure - status: 422
{
  "errors": "Customer not found"
}

```

---

<a name="forgot_password_handling"></a>

**_Forgot Password Handling_**

GET: `/reset_pasword?confirmation_token=CONFIRMATION-TOKEN-HERE`

**_Description:_** Validation of confirmation_token

**_Return value:_**
_Errors will be a comma separated string of messages_
```json

Success - status: 200
{
  "success": true
}

Failure - status: 422
{
  "errors": "Customer not found"
}

```


---


<a name="reset_password_handling"></a>

**_Reset Password Handling_**

POST: `/update_pasword`

**_Description:_** Validation of confirmation_token after customer changes their password

**_Payload:_**
```json
{
  "email": "example@mail.com",
  "password": "betterpassword"
}
```

**_Return value:_**
_Errors will be a comma separated string of messages_
```json

Success - status: 200
{
  // Complete customer record expect for password and validation_token
}

Failure - status: 422
{
  "errors": "Password is too short (minimum is 8 characters)"
}

```