
HARVESTCOIN SINGLE MASTERNODE GUIDE FOR WINDOWS - UPDATE 02
--------------------------------------------------------

Open and Run the HARVEST wallet for the first time.  In the lower left hand corner of the User Interface, you will see “Synchronizing with network” and other sync messages each time you open your HARVEST Wallet. If there is a problem synchronizing, it may say “No Block Source Available” instead. If this happens, just close and re-open the wallet until it synchronizes. 
Go to Help -> Debug Window and Select The Console Tab

In the Console window bottom field, type getaccountaddress 0 and copy the result. This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode. Pay 2500 HARVEST exactly into this address. No more, no less.
You need 15 confirmations to start your masternode.

Open yourself a new notepad to paste all your informations for future use

Now we need to open the wallet configuration file, it's in a hidden folder on your roaming folder so to access it:

Press once on the windows key on the bottom left of the keyboard, the type directly %appdata% and press enter.

It should open your roaming folder where you can find the Harvest folder

Enter the Harvest Folder and double click on Harvest.conf

It should open the file in Notepad. Then paste in the following two lines.

masternode=1
masternodeprivkey=

Go back to the wallet window. In the Console Debug window enter “masternode genkey” and copy the result. 
This is your MASTERNODE PRIVKEY.
Go back to the config file in Notepad and paste your privkey after the equals sign of “masternodeprivkey=”. 
Now save and close the Harvest.conf file.

Close the wallet by going to File -> Exit.

Open the HARVEST Wallet again by running Harvest-qt.exe. This is how you will always start the wallet going forward.

Go to Help -> Debug Window and select the console tab

Enter “masternode start”. You will see the response “Masternode started successfully”. Congratulations, your masternode is now running.
Now click the Masternodes tab that is now visible. You should see your new masternode appear in the list with the status PRE_ENABLE.
This will change to ENABLED after a small amount of time. 
All masternodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards.


