# Description

This page details the `Session` class. Instances of this class can be used to authenticate your API calls by creating a ArlulaAPI instance. To create an account and obtain API credentials go to the [Arlula signup page](https://api.arlula.com/signup). The Arlula API currently only supports a basic authentication system.

# Constructor

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `key` | `str` | required | The key of your Arlula API account |
| `secret` | `str` | required | The secret of your Arlula API account |

### Throws

Potentially throws an `ArlulaSessionError` with the error from the API.

# Methods

## `validate_creds()`

`validate_creds()` can be used to confirm that your credentials are correct. It is automatically run during object construction.

### Arguments

N/A

### Return Value

N/A

### Throws

Potentially throws an `ArlulaSessionError` with the error from the API.

# Examples

