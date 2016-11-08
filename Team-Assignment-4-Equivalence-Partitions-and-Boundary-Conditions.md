# Hint/Answer pairs

## When creating, pair does not already exist
`FlaskTestCase.test_hint_answer_already_exists` (1st half)

When a user tries to add a new hint/answer pair to the database, it should succeed if that pair does not already exist.

## When creating, pair does already exists
`FlaskTestCase.test_hint_answer_already_exists` (2nd half)

When a user tries to add a new hint/answer pair to the database, the application should show an error message if that pair already exists. The test for this is to repeat the operation from the previous equivalence partition.

# Logging in

## Logging in with a valid username and password
`LoginTest.test_login`

When a user supplies a valid username and password, the application should maintain a logged-in session for the user.

## Logging in with username, password, or both empty
`LoginTest.test_empty_login`

When a user does not supply one or both login fields, the application should redirect to the login page.

## Logging in with an invalid username and password
`LoginTest.test_invalid_login`

When a user supplies an incorrect username or password, the application should redirect to the login page.

## Logging in with a username that has not been registered
`LoginTest.test_non_existent_user`

When a user supplies a username that has not been registered, the application should redirect to the login page.

# Endpoints that require logging in

## Logged-in user attempts to view page
`TODO`

TODO

## Not-logged-in user attempts to view page
`LoginTest.test_login_required`

When a user that has not logged in attempts to view a page that requires logging in, the application should redirect to the login page.

# HTTP methods

## When there is any POST request and the browser supplies a valid CSRF token
`FlaskTestCase.test_validate_submit_get`
The browser makes a POST request and supplies a valid CSRF token, the application should allow the request.

## When there is any POST request and the browser does not supply a valid CSRF token
`FlaskTestCase.test_csrf_token_missing`

When the browser makes a POST request but does not supply a valid CSRF token, the application should respond with a 400 error.
