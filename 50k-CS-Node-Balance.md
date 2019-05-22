There is a node participating in consensus with the balance of 50 000+ CS. Both public and private key files can be found in the following folder: C:\Credits (they are generated during the first node run). In order to participate in the consensus, a user must have a balance of 50k CS on their wallet. 

![node_pic](https://user-images.githubusercontent.com/50901107/58171707-9501ae80-7c64-11e9-869a-5acd290bc66a.png)

In order to use Web wallet, go to https://wallet.credits.com/testnet or use the Desktop Wallet App. Some users experience technical issues using key files such as NodePrivate and NodePublic, when login into Desktop Wallet App. For a better user experience, it is suggested to create Json key by following given instructions:

1. Open the command line using shortcut (Win+R). Then type CMD
2. Write the commands in the given order:
cd C:\Credits ---->> Transition to Credits Folder

client.exe --dumpkeys KEY.json --------->> This will create json key (KEY – name of a key to be created. An arbitrary file name can be entered). 

If during the first node launch the keys were encrypted, then password must be entered. 

![pa1](https://user-images.githubusercontent.com/50901107/58171788-c37f8980-7c64-11e9-8ca4-2b6e73e60930.png)
