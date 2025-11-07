# Contribution Process

# Liberation Git Proccess

### General
1. Fork the repo on <https://github.com/violetsamber/Selkie-Liberation>
2. Clone your fork to your local machine
3. Create a branch on your fork and push changes to it
4. Host the multiplayer liberation misson locally and test your changes 
5. Go to <https://github.com/violetsamber/Selkie-Liberation/pulls> and at the top should be a button to let you make a pull request
6. Make sure you are asking to merge changes into the `dev` branch
7. Ping @goldie_dragon  in #arma-dev-chat and it will take a look at the PR and request changes if need be
8. I will then merge the changes into the `dev` branch
9. After the changes are merged into `dev` delete your branch or just dont do any more work on it things get messy if you try doing multiple PRs from the same branch

### Detailed
Later....


### Local testing
1. Copy the built `slklib_mehland.mehland.pbo` to your Arma3 MPMissons folder in the steam install folder
2. Host the Misson using the Multiplayer > Quickplay > Host Server > Host Server menu
3. Select `Mehland` and `Selkie Liberation Mehland`
4. Press play
5. Load into gameplay select the Platoon CO slot to be given zeus using the REASSIGN ZEUS scroll wheel command
6. Test your feature
For final testing before PR
7. Verify that `hemtt check` only has a warning about the unused stringtables.xml all other messages need to be resolved before merging
7. Also test that a sector can be loaded, and can be captured