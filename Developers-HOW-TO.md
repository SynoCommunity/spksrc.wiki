If you want to add something to spksrc, here is how to proceed


You are in SynoCommunity, no need to fork
-----------------------------------------

### For medium to large changes (new SPKs, new features, ...)
1. Clone spksrc `git clone https://github.com/SynoCommunity/spksrc.git`
2. Create a new branch: `git checkout -b newfeature`
3. *Do stuff in it...*
4. Go back in master branch: `git checkout master`
5. Update it: `git pull`
6. Merge your new feature with master: `git merge newfeature`
7. Push up-to-date with new feature master: `git push`

### For light changes (bugfixes, small new features, ...)
1. Clone spksrc `git clone https://github.com/SynoCommunity/spksrc.git` if not done already
2. Pull latest version: `git pull`
3. *Do stuff...*
4. When you're done, pull & push: `git pull && git push`

You are NOT in SynoCommunity fork it!
-------------------------------------

1. Fork spksrc and clone your fork `git clone https://You@github.com/You/spksrc.git`
2. Create a new branch with your additions `git checkout -b newfeature`
3. *Do stuff...*
4. Submit a pull request!