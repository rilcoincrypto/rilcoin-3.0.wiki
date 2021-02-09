
# Here some tutorials:

## Wallets backup

 BACKUP

-How do I backup my wallet?

Use the following instructions to create a backup of your wallet.

1) Close your wallet.
2) Open the folder “%APPDATA%\rilcoin\”.
3) Copy the file “wallet.dat” to a safe location.



-How do I export a private key?

Use the following instructions to export the private key of an address in your wallet.

1) Open the console of your wallet.

2) Unlocking your wallet is only required when you encrypted your wallet with a password.

Unlock your wallet using the following command:

walletpassphrase yourpassword 120

Replace the text “yourpassword” with the password used to encrypt your wallet.
The number 120 is the amount of seconds your wallet is unlocked.

Example:

walletpassphrase topsecretpassword 120

3) Export your private key using the following command:

dumpprivkey yourwalletaddress

Replace the text “yourwalletaddress” with an actual wallet address.

Example:

dumpprivkey TQhPf7kn6mDvi7CQVqdktP4dBgqRkugu6s

Example output:

VZt9WMWuJF5zbTCJSuX9cwZdtuMzPhz7EkAZUFBxsvak33wg8Kvr


RESTORE

-How do I import a private key?

Use the following instructions to import the private key of an address in your wallet.

1) Open the console of your wallet.

2) Unlocking your wallet is only required when you encrypted your wallet with a password.

Unlock your wallet using the following command:

walletpassphrase yourpassword 120

Replace the text “yourpassword” with the password used to encrypt your wallet.
The number 120 is the amount of seconds your wallet is unlocked.

Example:

walletpassphrase topsecretpassword 120

3) Import your private key using the following command:

importprivkey yourprivatekey

Replace the text “yourprivatekey” with your private key.

Example:

importprivkey VZt9WMWuJF5zbTCJSuX9cwZdtuMzPhz7EkAZUFBxsvak33wg8Kvr


-How do I restore my wallet?

Use the following instructions to restore a backup of your wallet.

Note: replace “rilcoin” with the name of your coin.

1) Close your wallet.
2) Open the folder “%APPDATA%\rilcoin\”.
3) Make an (extra) backup of the file “wallet.dat”.
4) Copy the file “wallet.dat” from your original backup to the folder “%APPDATA%\rilcoin\”.

## Thank you for supporting Rilcoin

https://rilcoin.org/images/svg/tur.svg
