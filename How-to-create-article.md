Currently we're running Pelican as an engine for DevOps.lv.
To create article for our page you must follow these steps:

### Clone this repository
``git clone https://github.com/devopslv/home.git``

### Enter content directory
``cd home/content``

### Create and checkout new branch
``git checkout -b <branch-name>``

### Write write write
Choose your preferred markup - Markdown on reStructuredText.
Currently we're using Pelican 3.6.3 - documentation on writing content can be found on [Pelican RTD](http://docs.getpelican.com/en/3.6.3/content.html)

Don't forget to include author, date, slug, tag and category metadata.

### Check your markup
From root directory - home/ - run ``make html`` to check if your markup compiles.

### Check your spelling
You can use whatever spelling checker you like - e.g., GNU aspell.

### Push your branch
``git add <your article> && git commit -m "<cool message>" && git push origin <branch-name>``
N.B. When writing commit messages follow [Chris Beams guidelines](http://chris.beams.io/posts/git-commit/)

### And make a pull request

That's it - someone will review it and merge it into master.