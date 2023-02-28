Dakle, evo uputstava kojih ćete se pridržavati kada radite na dokumentaciji kursa.

**Važno upozorenje!!! Dogovorili smo da istovremeno ne radimo na istim fajlovima, da ne bi došlo do konflikata prilikom pripajanja `main` grani. Ovo je neopnodno zbog prirode jupyter svezaka i nedostatka dobrih alata za rešavanje konflikata koji nastaju prilikom promena u njima.**

Usvojena strategija je tzv. **GitHub flow**, koji vizuelno predstavljen izgleda na sledeći način:

![GitHub Flow](https://www.flagship.io/wp-content/uploads/github-flow-branching-model.jpeg)

Više o drugim strategijama [ovde](https://www.flagship.io/git-branching-strategies/).

Više o usvojenom načinu rada:
- Grane se kreiraju za rad na dokumentaciji sesija ili listama zadatakka. Kreirate ih na github UI. Ovo je bolje, jer kasnije prilikom povlačenja grane u lokal, git zna koja je odgovarajuća grana na `origin`.
- Cela procedura rada u lokalu se može opisati sledećim nizom koraka:
```
# create a feature branch that is based off main
git checkout <<branch_name>>

# do your work
git add something
git commit -m "first commit"
git add another
git commit -m "second commit"

# rebase against main to pull in any changes that have been made
# since you started your feature branch.
git fetch
git rebase origin/main

# push your local changes up to the remote
git push

# if you've already pushed changes and have rebased, your history has changed
# so you will need to force the push
git fetch
git rebase origin/main
git push --force-with-lease
```
- PR (pull request) kreirate na github UI. Kada bar jedan od dvojice drugih kolega kaže da je sve u redu, može se izvršiti pripajanje `main` grani, i tu se rad na vašoj grani završava.

Više o prethodno navedenim koracima [ovde](https://gist.github.com/markreid/12e7c2203916b93d23c27a263f6091a0).
