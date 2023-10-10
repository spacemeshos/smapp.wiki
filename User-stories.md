In this wiki section, we are collecting user stories to be able to easily test them before releasing a new version of Smapp.

To make different scenarios clear, user stories should be divided by the User roles.
It makes more sense, in areas where some roles overlap.
For example, the transaction log for Smesher and User will contain a bit different set of possible data.

However, if some of the User stories are related to more than one Role, please specify the "simplest" one.

Check out the User roles below.

Examples:
- all kinds of roles will unlock the wallet — define such a user story under the **Smapper** role.
- both Smesher and Node-runner may want to check out node logs — define it under the **Node-runner** role

## User Story template
```
Title: As Role, I want to...
<Examples: As Smesher I want to check out when I started getting rewards / As User I want to send coins to another address>

Actions:
1. I open screen X
2. Click on button Y
3. Scroll down to Z

Expected result:
Describe how the User will understand that he gets the desired result
```

## [Smapper](https://github.com/spacemeshos/smapp/wiki/_Smapper-User-Stories)
A common user, that uses Smapp to do some transactions or check the balance

As Smapper, I want to...

* [Install Spacemesh Application (Smapp)](https://github.com/spacemeshos/smapp/wiki/_Install-Smapp)
* [Login to Smapp](https://github.com/spacemeshos/smapp/wiki/_Log-in-to-Smapp)
* [Log out of Smapp](https://github.com/spacemeshos/smapp/wiki/_Log-out-from-Smapp)
* [Change the password](https://github.com/spacemeshos/smapp/wiki/_Change-password)
* [Create the wallet (wallet only mode)](https://github.com/spacemeshos/smapp/wiki/_Create-the-wallet-only)
* [Restart Smapp](https://github.com/spacemeshos/smapp/wiki/_Restart-Smapp)
* [Use Smapp with no latency or high CPU/RAM usage](https://github.com/spacemeshos/smapp/wiki/_No-resources-issues)
* [Copy my Account address](https://github.com/spacemeshos/smapp/wiki/_Copy-Account-Address)
* [Add Contacts](https://github.com/spacemeshos/smapp/wiki/_Add-Contacts)
* [Delete Contacts](https://github.com/spacemeshos/smapp/wiki/_Delete-Contacts)
* [Spawn my Wallet](https://github.com/spacemeshos/smapp/wiki/_Spawn)
* [Request SMH](https://github.com/spacemeshos/smapp/wiki/_Request-SMH)
* [Receive SMH](https://github.com/spacemeshos/smapp/wiki/_Receive-SMH)
* [Send the SMH](https://github.com/spacemeshos/smapp/wiki/_Send-SMH)
* [Review Transactions log](https://github.com/spacemeshos/smapp/wiki/_Review-Transactions-log)
* [Back up my Wallet to the file](https://github.com/spacemeshos/smapp/wiki/_Backup-to-file)
* [Restore my Wallet from the file](https://github.com/spacemeshos/smapp/wiki/_Restore-with-file)
* [Backup my Wallet using the 12 Words method](https://github.com/spacemeshos/smapp/wiki/_Backup-with-12-Words)
* [Restore my Wallet from 12 Words](https://github.com/spacemeshos/smapp/wiki/_Restore-with-words)
* [Add an Account](https://github.com/spacemeshos/smapp/wiki/_Add-Account)
* [Change the application skin](https://github.com/spacemeshos/smapp/wiki/_Change-Smapp-skin)
* [Rename my Wallet](https://github.com/spacemeshos/smapp/wiki/_Rename-Wallet)
* [Rename my Account](https://github.com/spacemeshos/smapp/wiki/_Rename-Account)
* [Create a signature](https://github.com/spacemeshos/smapp/wiki/_Sign-txt)
* [Set Smapp to auto start](https://github.com/spacemeshos/smapp/wiki/_Smapp-Autostart)
* [Create another Wallet](https://github.com/spacemeshos/smapp/wiki/_Create-another-Wallet)
* [Open other Wallet](https://github.com/spacemeshos/smapp/wiki/_Open-Wallet)
* [Delete a Wallet](https://github.com/spacemeshos/smapp/wiki/_Delete-Wallet)
* [Reinstall Spacemesh Application](https://github.com/spacemeshos/smapp/wiki/_Reinstall-SMAPP)
* [Filter the Transactions log (feature suggestion)](https://github.com/spacemeshos/smapp/wiki/_Filter-Transactions)
* [Export Transactions log (feature suggestion)](https://github.com/spacemeshos/smapp/wiki/_Export-Transactions-log)
* [Report an issue](https://github.com/spacemeshos/smapp/wiki/_Report-Issue)

***




## [Node Runner](https://github.com/spacemeshos/smapp/wiki/_Node-Runner-User-Stories)
A User, who runs the local node. Such users will surely interact with the local node, might need to check Node logs and etc. Besides this, the node-runner can run the node without smashing..

As Node-runner, I want to...

* [Create a Wallet + Node](https://github.com/spacemeshos/smapp/wiki/_Create-Wallet-Node)
* [View the Spacemesh Application logs files](https://github.com/spacemeshos/smapp/wiki/_View-Logs)
* [Move node data directory](https://github.com/spacemeshos/smapp/wiki/_Move-node)
* [Set up the local node TCP and UDP port number](https://github.com/spacemeshos/smapp/wiki/_Change-port)
* [Change application mode](https://github.com/spacemeshos/smapp/wiki/_Change-mode)


## [Smesher](https://github.com/spacemeshos/smapp/wiki/_Smesher-User-Stories)
A User, who runs the local node and sets up smeshing to participate in the network decentralization and get rewards for it.


As Smesher, I want to...

* [Set up POS data](https://github.com/spacemeshos/smapp/wiki/_Setup-POS)
* [Smesh](https://github.com/spacemeshos/smapp/wiki/_Smesh)
* [Edit POS data](https://github.com/spacemeshos/smapp/wiki/_Edit-POS)
* [Delete PoS data](https://github.com/spacemeshos/smapp/wiki/_Delete-POS)
* [Resume POS data creation](https://github.com/spacemeshos/smapp/wiki/_Resume-POS)
* [Know the estimated reward for disk allocation](https://github.com/spacemeshos/smapp/wiki/_Know-the-reward)