
## Problematic boundaries

As of the end of [iteration one](https://trello.com/b/j1ojqHO0/xword-board) the entirety of the relevant stored state comes in the the stored answers, which subsequently comprise the actual crossword, and the user credentials.

Let us partition the set of all UTF-8 strings along two dimensions: length and composition.


Length is easy enough: strings longer than the dimension of the board can obviously not be placed, so test for and reject this condition. Similarly, although there is possibly an interpretation of length one strings, these are really not all that interesting, so we choose to disallow them: that is, we test for and reject them. So: words of length 1, 2, and 26 seem like an equivalence partition in this dimension. 

For composition: our crossword puzzle only supports inputs of A through Z, and although it is neither conceptually nor technologically difficult to relax this restriction, it seems not very worthwhile to do so. An equivalence partition thus appears to be a well-formed word like 'WORD', one in lower case (which we will minimally support by casting to upper case, we are never that clear on casing), and a few different types of characters that are not in[A-Za-z]. 




# Hint/Answer pairs (all cases apply to overall puzzle as well)

## When creating, pair does not already exist
`FlaskTestCase.test_hint_answer_already_exists` (1st half)

When a user tries to add a new hint/answer pair to the database, it should succeed if that pair does not already exist.

## When creating, pair does already exists
`FlaskTestCase.test_hint_answer_already_exists` (2nd half)

When a user tries to add a new hint/answer pair to the database, the application should show an error message if that pair already exists. The test for this is to repeat the operation from the previous equivalence partition.

## When creating, the answer only uses the characters A-Z.
`SubmitHintAnswerPairTest.test_submit_pair`

When a user submits a hint/answer pair that only uses the characters A-Z, it should succeed.

## When creating, the answer uses a character that is not in [A-Za-z].
`SubmitHintAnswerPairTest.test_submit_quote`
`SubmitHintAnswerPairTest.test_submit_numbers`
`SubmitHintAnswerPairTest.test_submit_dash`
`SubmitHintAnswerPairTest.test_submit_spaces`

When a user submits a hint/answer pair in which the answer uses a character outside of A-Z (such as a quotation mark, a letter like ū, or a character like 的場), the application should show an error message.

## When creating, the answer is empty.
`SubmitHintAnswerPairTest.test_submit_empty`

When a user submits a hint/answer pair in which the answer is empty (`''`), the application should show an error message.

## When creating, the answer is too long.
`SubmitHintAnswerPairTest.test_submit_long`

When a user submits a hint/answer pair in which the answer is longer than 25 characters, the application should show an error message.


# Crossword puzzle creation

## Correct puzzle
`PlayPuzzleTest.test_with_puzzle`

A list of answers is correctly placed.

## Incorrect puzzle
`PlayPuzzleTest.test_create_disjoint_answers`

A list of answers that cannot form a spatially coherent crossword puzzle results in an error.



# Registering a new user account

## Registering "as intended"
`RegisterTest.test_register`

When a user supplies a new username, a password, and confirms that password, the application should create a new account with those details.

## Registering with an empty field
`LoginTest.test_empty_register`

When a user does not supply any of the registration fields, the application should redirect to the registration page.

## Registering with different values for password and password confirmation
`LoginTest.test_invalid_confirm`

When a user supplies different values for the password and password confirmation, the application should redirect to the registration page.

## Registering a username that already exists
`LoginTest.test_already_registered`

When a user supplies a username for an existing account, the application should redirect to the registration page.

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
`PlayPuzzleTest.test_no_puzzle`

When a user has logged in, the application should allow them access to pages that require logging in.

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
