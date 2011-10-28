Howto update rundeck.org site with new docs
--------------------

We will create a submodule in the gh-pages, containing the docsX.Y branch of [[Rundeck-docs]] repository.

1. Checkout/clone the gh-pages branch of dtolabs/rundeck

        mkdir rundeck-pages
        cd rundeck-pages
        git init
        git remote add origin git@github.com:dtolabs/rundeck.git
        git fetch origin gh-pages:gh-pages
        git checkout gh-pages

2. Now we will add the docsX.Y branch of [[Rundeck-docs]] in a subdirectory directory called "X.Y":

    **Important**: use the "Git Read-Only" URL: `git://github.com/dtolabs/rundeck-docs.git`

        mkdir X.Y
        cd X.Y
        git init
        git remote add origin git://github.com/dtolabs/rundeck-docs.git
        git fetch origin docsX.Y:docsX.Y
        git checkout docsX.Y
        cd ..

3. Now add the subdirectory as a submodule:

        git submodule add git://github.com/dtolabs/rundeck-docs.git X.Y
        git add X.Y
        git commit -m "Added docs version X.Y"
        git push origin gh-pages