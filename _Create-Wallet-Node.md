## As Node-runner, I want to create the wallet (local-node mode)

Actions:

1. Open Smapp
2. Click "Create"
3. Choose "Wallet+Node"
4. Choose "Standard Wallet"
5. Choose the network and click "Next"
6. Choose the mnemonic security level (12 or 24 words)
7. Type a password twice (no requirements for the length or complexity)
8. Set the custom name of the Wallet (optional field, max 31 characters, may contain only latin letters, numbers, underscore, and hyphen)
9. Set up the mnemonics backup (optional, there's a "Skip" button)
10. See the confirmation screen with a link to the wallet file location and a "go to wallet" button that opens the Wallet overview screen in smapp.

Expected result:
* A valid .json wallet file is created in the default Smapp directory
* The wallet custom name is displayed in the app and as the file name. 
* Smapp is opened on the wallet overview screen
* The network is connected and starts syncing (or already synced, if the node was synced before)
* Smapp is in the local node mode, we can set up smeshing. 