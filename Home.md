##### Configuring Line Endings
git config --global core.autocrlf auto

##### Configuring Push Default

git config --global push.default simple

##### Configuring Pull Default

git config --global pull.rebase true


##### Configuring Reuse Recorded Resolution (ReReRe)
###### Records all fixes to merge conflicts
###### Reuses them automatically if the same conflict recurs

git config --global rerere.enabled true


##### Configuring Output Colors
###### Colorizes output to improve readibility

git config --global color.ui true


##### Configuring Aliases

###### Configuring Aliases - "git s"
git config --global alias.s "status -s"

###### Configuring Aliases - "git lg"
git config --global alias.lg "log --oneline --decorate --all --graph"





