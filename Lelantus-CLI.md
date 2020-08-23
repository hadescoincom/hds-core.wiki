## Overview
Conceptually, Lelantus is a mean which allows to avoid UXTO linkability in transactions graph. To make UTXOs unlinked user should insert regular HDS UTXO into _shielded pool_, converting these UTXOs into _shielded UTXOs_ and then, after some time extract them back as _unlinked_ UTXOs. _Shielded UTXO_ belonging to the wallet could be detected by the node with owner key (as regular utxo), and user can use this info to extract these coins back.


## Unlinking UTXO

## Direct anonymous payments
With Lelantus we are able to without need to be online, this is also known as one-side payments. To make them we need to accomplish the following steps:

### Receiver
1. Receiver have to generate a token with needed quantity of vouchers (allowed number of payments)  
    ```
    ./hds-wallet get_token --voucher_count=3 
    ```

1. Send this token to the sender, and go offline 

### Sender 
1. Sender can use received token to make payments as many times as many vouchers this token has.  
    ```
    ./hds_wallet insert_to_pool -r <token> -n <node address> -a <amount> -f <fee>
    ```

### Receiver
1. Receiver after a while should check if he has _shielded UTXOs_
    ```
    ./hds_wallet info --shielded_utxos
    ```
1. And then use this info for extracting UTXOs from pool
    ```
    ./hds_wallet extract_from_pool -a <amount> -f <fee> --shielded_id=<id from info>
    ```