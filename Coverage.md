
The status of our code (statement) coverage can be seen at https://coveralls.io/builds/9072635. We have also begun to look at branch coverage using nose, but unfortunately coveralls.io does not appear to support this metric, so we have to settle for less swanky terminal output (which can be seen in the build logs, at https://travis-ci.org/A-star-vengers/xword). 

As of the time of this writing, statement coverage was around 91% and our branch coverage was a bit less satisfactory, we have 24 branches in total in our main 'views.py' that are not covered. Using this information, however, we were able to increase our coverage further from an average coverage percentage of 89.447% to 90.818%. The biggest impact was in app/views.py where we increased coverage from 84.04% to 87.96%. We had some edge cases that we did not have tested in our test suite such as mismatching post parameters to the submit_pairs page. Adding tests to account for these edge cases increased coverage.

Why is it still not 100%? Quantitatively, the culprit is 'views.py', which should perhaps not be surprising, as it contains the overwhelming majority of the application logic. The reason for the incomplete coverage can, I think, be understood in three main groups:

The first is logic which should be tested, but which we have not (yet) done: Obvious enough, we did not have enough time. For these the best action would be to write the needed test cases, though as one might hope, empirically these are a lot of corner cases which are pretty simple: checking zero-length words or too-long strings, e.g. (so they are fairly "low risk"). 

The second is logic which should be removed, because it is obsolete. For these, the right thing to do would be to carefully excise the logic. Again, I judge these to be mostly low-risk, for example checking cases which (hopefully) can no longer occur due to subsequent changes. I am afraid that we built up a bit of technical debt in making last-minute changes to the code for previous assignments.

Lastly, some logic is not exercised by our unit tests, but is exercised elsewhere (for example, in "black box" method such as a human usage or Selenium-style automated client-side input testing), or is meant to future-proof the code. For an example of the latter, consider (https://github.com/A-star-vengers/xword/blob/master/tests/test_views.py#L838)

    texists = Theme.query.filter_by(theme=pair["theme"]).first() 
    if texists:
        tid = texists.tid
    else:
        theme = Theme(pair["theme"])
        db.session.add(theme)
        db.session.commit()   
        tid = theme.tid 

the 'if texists:' branch is (currently) exercised, but that does not mean that it should be exercised or else removed. This logic is necessary to make this test independent to the addition of another test which may interact with it. 


The other major contributor is 'crossword.py', which despite appearances is more of a library function than our code: as discussed in an earlier assignment, we took it from someone's blog. It is not great code, but it gets the job done, and we have not seen any overt bugs (there was a bit of unexpected behaviour, but this can be understood as mismatches in expectations). It is also too general in that it includes some functionality that we would never need. 

So while it would be pretty easy to bump up coverage by reworking it a bit, we do not view it as necessary, for basically the same reason that we do not open up flask or sqlalchemy just to improve coverage. 






