# base4445
Monitoring ETH Sent to New Contracts
if tx["to"] and w3.eth.get_code(tx["to"]) == b"":
    print("ETH sent to new contract")
