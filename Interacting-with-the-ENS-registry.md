# Interacting with the ENS registry

The ENS registry forms the central component of ENS, mapping from hashed names to resolvers, as well as the owners of the names and their TTL (caching time-to-live).

Before you can make any changes to the ENS registry, you need to control an account that has ownership of a name in ENS. To obtain an ENS name on the Ropsten testnet, see [[registering a name with the auction registrar|AuctionRegistration]]. Alternately, you can obtain a subdomain from someone else who owns a domain, or [[deploy your own ENS registry|Deploying-ENS]]. Note that while anyone can deploy their own ENS registry, those names will only be resolvable by users who reference that registry in their code.

## Updating the registry from an Ethereum console

First, create a web3 contract instance that's aware of the ENS registry ABI:

    var ensContract = eth.contract([{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"resolver","outputs":[{"name":"","type":"address"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"label","type":"bytes32"},{"name":"owner","type":"address"}],"name":"setSubnodeOwner","outputs":[],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"ttl","type":"uint64"}],"name":"setTTL","outputs":[],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"ttl","outputs":[{"name":"","type":"uint64"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"resolver","type":"address"}],"name":"setResolver","outputs":[],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"owner","type":"address"}],"name":"setOwner","outputs":[],"payable":false,"type":"function"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":false,"name":"owner","type":"address"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":true,"name":"label","type":"bytes32"},{"indexed":false,"name":"owner","type":"address"}],"name":"NewOwner","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":false,"name":"resolver","type":"address"}],"name":"NewResolver","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":false,"name":"ttl","type":"uint64"}],"name":"NewTTL","type":"event"}]);

On Ropsten, the public ENS registry is deployed at `0x112234455c3a32fd11230c42e7bccd4a84e02010`. Instantiate a contract instance with the address of the registry you want to interact with:

    var ens = ensContract.at('0x112234455c3a32fd11230c42e7bccd4a84e02010');

Finally, to facilitate deriving node IDs from human-readable names, define the namehash function:

    function namehash(name) {
        var node = '0x0000000000000000000000000000000000000000000000000000000000000000';
        if(name != '') {
            var labels = name.split(".");
            for(var i = labels.length - 1; i >= 0; i--) {
                node = web3.sha3(node + web3.sha3(labels[i]).slice(2), {encoding: 'hex'});
            }
        }
        return node.toString();
    }

You can now use the registry interface as documented in [EIP 137](https://github.com/ethereum/EIPs/issues/137).

### Getting the owner of a name

You can retrieve the address of a name's owner using the `owner` function:

    > ens.owner(namehash('somename.eth'));
    "0xa303ddc620aa7d1390baccc8a495508b183fab59"

### Getting the resolver for a name

You can retrieve the address of a name's resolver using the `resolver` function:

    > ens.resolver(namehash('somename.eth'));
    "0xc68de5b43c3d980b0c110a77a5f78d3c4c4d63b4"

### Setting a name's resolver

You can set the resolver contract for a name using `setResolver`:

    > ens.setResolver(namehash('somename.eth'), resolverAddress, {from: eth.accounts[0]});

A resolver is any contract that implements the resolver interface implemented in [EIP 137](https://github.com/ethereum/EIPs/issues/137). You can deploy your own resolver, or you can use a publicly available one; on the mainnet, a simple resolver that supports 'address' records and is usable by anyone is available at `0x71e122fc87aa184b966dfaaa81f9f37f45da9bae`. To use it, first set it as the resolver for your name:

    ens.setResolver(namehash('somename.eth'), '0x71e122fc87aa184b966dfaaa81f9f37f45da9bae', {from: eth.accounts[0]});

Then, construct a contract interface to it:

    var resolverContract = eth.contract([{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"addr","outputs":[{"name":"ret","type":"address"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"node","type":"bytes32"},{"name":"kind","type":"bytes32"}],"name":"has","outputs":[{"name":"","type":"bool"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"addr","type":"address"}],"name":"setAddr","outputs":[],"payable":false,"type":"function"},{"inputs":[{"name":"ensAddr","type":"address"}],"type":"constructor"},{"payable":false,"type":"fallback"}]);
    var resolver = resolverContract.at('0x71e122fc87aa184b966dfaaa81f9f37f45da9bae');

Finally, call the resolver's `setAddr` method to set the address the name resolves to:

    resolver.setAddr(namehash('somename.eth'), eth.accounts[0], {from: eth.accounts[0]})

The above example configures 'somename.eth' to resolve to the address of your primary account.

### Transferring a name

You can transfer ownership of a name you control to someone else using `setOwner`:

    > ens.setOwner(namehash('somename.eth'), newOwner, {from: eth.accounts[0]});

### Creating a subdomain

You can assign ownership of subdomains of any name you own with the `setSubnodeOwner` function. For instance, to create a subdomain 'foo.somename.eth' and set yourself as the owner:

    > ens.setSubnodeOwner(namehash('somename.eth'), web3.sha3('foo'), eth.accounts[0], {from: eth.accounts[0]});

Or, to assign someone else as the owner:

    > ens.setSubnodeOwner(namehash('somename.eth'), web3.sha3('foo'), someAccount, {from: eth.accounts[0]});

Note the use of `web3.sha3()` instead of `namehash()` when specifying the subdomain being allocated.

The owner of a name can reassign ownership of subdomains at any time, even if they're owned by someone else.

## Interacting with ENS from a DApp

An [NPM module](https://www.npmjs.com/package/ethereum-ens) is available to facilitate interacting with the ENS from Javascript-based DApps.

## Interacting with ENS from a contract

The ENS registry interface can be found [here](https://github.com/ethereum/ens/blob/master/interface.sol). Using this, and the address of the ENS registry, contracts can read and write the ENS registry directly.

A Solidity library to facilitate this will be available soon.