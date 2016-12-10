
"Our application is a social crossword puzzle site. It allows multiple users to author hint/answers pairs, the create puzzles from hint/answer pairs, and to play user-created puzzles, whilst comparing their performance to others, and offering feedback on the quality of puzzles."

"Our demonstration will proceed in two parts, in the first we will demonstrate a single, one-agent workflow: creating an account, adding hint/answer pairs to the database, creating a puzzle, and playing the puzzle. In the second, we show how users interact through a fairly detailed shared state."



1. "Right, so first we must register and signup, this is quite straightforward." -- Register and login with username: test, email: test@test, password: test, confirm: test


2. "Next, we will submit some hints and answers to the database for further use. In doing so, we will also add some metadata to each entry, for subsequent curation" -- Click on "Submit Hint/Answer". 
  * Enter the following data, in the form (Hint, Answer, Themes) (click the "plus" sign to add a further field), clicking "Add Hint Answer Pair For Submission" after each
     - ("one", "one", {"odd"})
     - ("two", "two", {"even"})
     - ("three", "three", {"odd"})
     - ("eight", "eight", {"even"})
     - ("fifteen", "fifteen", {"odd"})
     - ("sixteen", "sixteen", {"even"})
  * Click "Submit Hint Answer Pairs For Future Puzzles". 

3. "Now that we have some questions, we can move on to creating a puzzle. We will simulate searching for hint/answer pairs by theme." -- Click "Create Puzzle" 
  * Enter "even" in "Theme for suggestions" and verify that "two", "eight", "sixteen" are shown. Add all three. 
  * Clear the "Theme for suggestions" box and click "Get Different Suggestions", add all remaining hint/answer pairs. 
  * Enter "test puzzle" for "Puzzle Title", 20 for "Number of rows", and 15 for "Number of columns". 
  * Click "Create Puzzle!".

4. "Now that we have created a puzzle, we can play it. Note how the creator of the puzzle and the authors of the question are acknowledged." -- Click "Play Puzzles" 
  * Solve the puzzle to completion (by construction, each answer is the same as the hint), rate the puzzle five stars. 

5. "Now, we can move on to showing the shared state between users" Logout and register and login with username: test2, email: test2@test2, password: test2, confirm: test2

6. "Note how 'test puzzle' was rated five earlier, and it renders with five stars." -- Click on "Browse Puzzles" 
  * Click "test puzzle" 
  * Solve the puzzle to completion (by construction, each answer is the same as the hint), rate the puzzle three stars. 

7. "Now let us check that the updates to that puzzle's information was picked up. Note how the rating has fallen to four stars, the average of five (which it had before) and the three we just rated it. Note also how the leaderboard has been updated with the current ranking." -- Click on "Browse Puzzle"
  * Click "test puzzle"
  * Verify that the leaderboard contains entries for both "test" and "test2"