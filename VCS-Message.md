
## GIT

Add vcs:message as pre-commit-message hook.

Create or modify the file `.git/hooks/prepare-commit-msg`
and insert the following command:

    bin/phpsemver vcs:message --prefix '# - ' HEAD . | cat - $1 > $1.phpsemver
    mv $1.phpsemver $1
    
Feel free to add more options like `-R` to choose the right configuration.
You may want to have a more general configuration for commits with less details.