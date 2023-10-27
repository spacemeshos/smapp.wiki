## As Smesher, I want to set up the Proof of Space data 

Actions:

1. I open the Smeshing screen.
1. I click "Setup Proof of Space".
1. I select the "Proof of Space" directory and click Next
1. I can run the benchmark or choose the preferred option and click Next.
1. I set up POS size - I enter the desired number of units in the input field (or use arrows to increase or decrease the number),it should automatically recalculate and show the final space size 
1. I can set up Max file size (optional). This field configures the max size of one generated file. It depends on the file system's limitations.
1. I choose the preferred processor or continue with the default one (the fastest one is chosen automatically). 
1. I decide which Account Address will be my coinbase - I can use the default, use the drop-down list or paste manually any valid address that I want to receive the rewards on. 
1. On the summary screen, I check all the details (data directory, data size, max file size, provider, data generation max speed) and click "Create Data".
1. On the confirmation screen, I read the important info, click "Got It" and return to the Smeshing screen.

Expected result:

* I should not be able to start Smeshing if I assign a non-empty directory, especially any folder containing the old POS data. 
* After some time (if the Network is synced), The status should be set to "Smeshing", and Rewards should start appearing in the log and Wallet balance. 
* In the POS directory, there should be as many POS files as the number of units we chose.
* The files should have the size we set as "max file size"
* the node should restart after successful POS setup
* the POS providers should show the hashing speed correctly.
* The benchmark returns the correct results - shows max POS size that should be generated for the chosen nonces and CPU cores assignment.


