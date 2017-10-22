### ------------------------------------
### Multiple Masternodes setup Guide
### ------------------------------------
Step-by-step guide for starting multiple masternodes(3 masternodes in this example)

**Requirements**

 - Harwest wallet running on your local computer with at least 2500 harvestcoins for every masternode
 - white static IP with open ports for masternodes
## **STEP 1 :Prepairingmasternodes**

1 - Choose the place where you will hold you masternodes dirs (you need 1Gb free space for every masternode)

2 - Create folder "HarvestMN1" there

3 - Copy file "Harvest-qt.exe" in folder "HarvestMN1"

4 - Create in folder "HarvestMN1" new folder "data"

5 - Copy file "blk0001.dat" and folder "txleveldb" in created folder "data" 

6 - Rename "Harvest-qt.exe" to the "Harvest-mn1.exe" 

7 - Press Win+R and type "cmd" and press Enter

8 - Now type there: 
echo start Harvest-mn1.exe -datadir=./data > %homepath%/Desktop/startmn1.cmd

9 - Move file "startmn1.cmd" from Desktop to the "HarvestMN1" folder

10 - Repeat the process from step 2 for each masternode you want to created, with changing mn1 to mn2, mn3

11 - Run startmn1.cmd, startmn2.cmd and startmn3.cmd, wait for complete loading wallets and complete syncing with blockchain

12 - Send exact 2500.00000 coins to all the 3 wallets one by one.

13 - Wait for 1 confirmation of each transaction and only then go to the Help >> Debug console

14 - Run command "masternodegenkey" and write down generated key (this is your masternode private key)

15 - Open the config files (Harvest.conf) of the 3 wallets that we had setup till now. 

     The Harvest folder is located at C:/users/***Your windows username***/appdata(hidden)/roaming/Harvest

16 - Write these 2 lines in the Harvest.conf file:

masternode=1
masternodeprivkey=your-masternode-key-here

17 - Save file, exit file. Wait for 15 confirmations for the 2500 coins

18 - Go to wallet console and type "masternode start walletkey"

19 - You will get message masternode started successfully. Now keep wallet as it is, online 24/7 to get rewards.   