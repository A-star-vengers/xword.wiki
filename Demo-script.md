
"Our application is a social crossword puzzle site. It allows multiple users to author hint/answers pairs, the create puzzles from hint/answer pairs, and to play user-created puzzles, whilst comparing their performance to others, and offering feedback on the quality of puzzles."

"Our demonstration will proceed in two parts, in the first we will demonstrate a single, one-agent workflow: creating an account, adding hint/answer pairs to the database, creating a puzzle, and playing the puzzle. In the second, we show how users interact through a fairly detailed shared state."



1. "Right, so first we must register and signup, this is quite straightforward." -- Register and login with username: test, email: test@test, password: test, confirm: test


2. "Next, we will submit some hints and answers to the database for further use. In doing so, we will also add some metadata to each entry, for subsequent curation" -- Click on "Submit Hint/Answer". 
  * Enter the following data, in the form (Hint, Answer, Themes) (click the "plus" sign to add a further field), clicking "Add Hint Answer Pair For Submission" after each
     - ("one", "one", {"odd", "number"})
     - ("two", "two", {"even", "prime", "base2"})
     - ("three", "three", {"odd", "number", "prime"})
     - ("eight", "eight", {"even", "number", "base2"})
     - ("fifteen", "fifteen", {"odd", "number"})
     - ("sixteen", "sixteen", {"even", "number", "base2", "square"})
     - ("horse", "horse", {"mammal", "number"})

  * Click "Edit pair" next to the staged ("horse", "horse") entry: click the "-" box next to "number", and enter "animal" in the empty theme box, then click "Add Hint Answer Pair For Submission". 
  * Click "Submit Hint Answer Pairs For Future Puzzles". 


3. "Now that we have some questions, we can move on to creating a puzzle. We will simulate searching for hint/answer pairs by theme." -- Click "Create Puzzle" 
  * Enter "base2" in "Theme for suggestions" and verify that "two", "eight", "sixteen" are shown. Add all three. Remove "two". 
  * Enter "prime" in "Theme for suggestions" and verify that "two", and "three" are shown. Add them both. 
  * Enter "number" in "Theme for suggestions", and verify that "one" and "fifteen" are shown. Add them both. 
  * Enter "animal" in "Theme for suggestions" and verify that "horse" is shown. Add it. 
  * Clear the "Theme for suggestions" box and click "Get Different Suggestions", and verify that no more suggestions are shown. 
  * Enter "test puzzle" for "Puzzle Title", 20 for "Number of rows", and 15 for "Number of columns". 
  * Click "Create Puzzle!".


4. "Now that we have created a puzzle, we can play it. Note how the creator of the puzzle and the authors of the question are acknowledged." -- Click "Play Puzzles" 
  * Enter a correct response for one answer, verify that a check mark appears next to the hint. 
  * Change one letter to an incorrect entry, verify that the check mark is removed, replace once again with the correct letter.
  * Continue solving the puzzle to completion (by construction, each answer is the same as the hint), rate the puzzle five stars. 

5. Logout

"Now, we can move on to showing the shared state between users"

1. "Again, it starts with registering and logging in, a different user this time" -- Register and login with username: test2, email: test2@test2, password: test2, confirm: test2

2. "Let's add a few more questions, necessary to full exhibit the logic" -- Click on "Submit Hint/Answer"
  * Enter the following data, in the form (Hint, Answer, Themes) (click the "plus" sign to add a further field), clicking "Add Hint Answer Pair For Submission" after each
    - ("eagle", "eagle", {"animal", "bird"})
    - ("anteater", "anteater", {"animal", "mammal"})
  * Click "Submit Hint Answer Pairs For Future Puzzles". 

3. "And we will create another puzzle" -- Click "Create Puzzles" 
  * Enter "mammal" in "Theme for suggestions" and verify that "horse" and "anteater" are shown. Add them both.
  * Clear the "Theme for suggestions" field and click "Get Different Suggestions!", verify that six suggestions are shown. Add them all. 
  * Click "Get Different Suggestions!" once more, verify that the remaining suggestion is shown. Add it. 
  * Enter "Another puzzle" in the "Enter Puzzle Title" field, and 20 in both the "Number of rows" and "Number of column" fields. Click "Create Puzzle!"

4. "This time, instead of simply navigating to 'Play Puzzle', we have more than one puzzle, so to access a particular one, we should browse for it. Note how 'test puzzle' was rated five earlier, and it renders with five stars." -- Click on "Browse Puzzles" 
  * Click "test puzzle" 
  * Solve the puzzle to completion (by construction, each answer is the same as the hint), rate the puzzle three stars. 

5. "Now let us check that the updates to that puzzle's information was picked up. Note how the rating has fallen to four stars, the average of five (which it had before) and the three we just rated it. Note also how the leaderboard has been updated with the current ranking." -- Click on "Browse Puzzle"
  * Click "test puzzle"
  * Verify that the leaderboard contains entries for both "test" and "test2"

6. "Lastly, let us check that puzzles using information from multiple users renders correctly." -- Click on "Browse Puzzles"
  * Click on "Another puzzle"
  * Verify that the title reads "Another puzzle\nCreated by test2\nWith answers authored by test and test2". 
