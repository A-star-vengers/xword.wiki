
We also learned about a slightly annoying feature: Selenium-style automated client-side input testing does not well lend itself to coverage metrics, but I guess that's because it is not really whitebox testing. 


The code 'crossword.py' should really be thought about more like a library function, as it was taken from 

We tried to up the code coverage in our tests, but were less concerned with this. For example, in the lines

    texists = Theme.query.filter_by(theme=pair["theme"]).first()
    
    if texists:
        tid = texists.tid
    else:
        theme = Theme(pair["theme"])
        db.session.add(theme)
        db.session.commit()
    
        tid = theme.tid 



the 'if texists:' branch is (currently) exercised, but that does not mean that it should be exercised or else removed. This logic is necessary to make this test independent to the addition of another test which may interact with it. 


As well, if a 

We also learned about a slightly annoying feature: Selenium-style automated client-side input testing does not well lend itself to coverage metrics, but I guess that's because it is not really whitebox testing. 


