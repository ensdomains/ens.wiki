# Registering a name with the FIFS registrar

This guide assumes that you are attempting to register a name with a registrar that implements the first-in-first-served interface for registering domains. The public ENS deployment on Ropsten uses the auction registrar instead; to learn how to register a name with that, read [[this guide|Registering-a-name-with-the-auction-registrar]] instead.

For simplicity, this guide assumes the FIFS registrar is deployed at the root of the ENS hierarchy - that is, it lets you register top-level domains.

First, create a contract definition for the FIFS registrar:

    var registrarContract = eth.contract([{"constant":false,"inputs":[{"name":"subnode","type":"bytes32"},{"name":"owner","type":"address"}],"name":"register","outputs":[],"payable":false,"type":"function"},{"inputs":[{"name":"ensAddr","type":"address"},{"name":"node","type":"bytes32"}],"type":"constructor"}]);

Next, obtain the address of the FIFS registrar, and create a contract instance with that address. If you have already created an instance of the ENS registry contract by following [[this guide|Interacting-with-the-ENS-registry]], you can fetch the FIFS registrar address from ENS as follows:

    var registrar = registrarContract.at(ens.owner(0));

Here, 0 is the address of the root node, and assumes the registrar you want to register with is for the root. If you don't have an ens instance already, you can specify the address of the registrar manually:

    var registrar = registrarContract.at('0x1234...');

The FIFS registrar's interface is extremely simple, and exposes a method called `register` that you can call with the (hashed) name you want to register. To register a name, simply call that method to send a registration transaction:

    registrar.register(web3.sha3('myname'), eth.accounts[0], {from: eth.accounts[0]});

Once this transaction is mined, assuming the name was not already assigned, it will be assigned to you, and you can proceed to [[interact with the registry using your new name|Interacting-with-the-ENS-registry]].