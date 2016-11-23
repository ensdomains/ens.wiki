# ENS

ENS is the Ethereum Name Service, a distributed, extensible naming system based on the Ethereum blockchain.

ENS can be used to resolve a wide variety of resources. The initial standard for ENS defines resolution for Ethereum addresses, but the system is extensible by design, allowing more resource types to be resolved in future without the core components of ENS requiring upgrades.

ENS is deployed on the Ropsten testnet at [0x112234455c3a32fd11230c42e7bccd4a84e02010](https://testnet.etherscan.io/address/0x112234455c3a32fd11230c42e7bccd4a84e02010).

## Quickstart

Just want to get a name and make it resolve to something? Here's how.

First, [register a .eth domain](https://github.com/ethereum/ens/wiki/Registering-a-name-with-the-FIFS-registrar).

Next, open an Ethereum console window, and define a couple of contracts:

    var ensContract = eth.contract([{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"resolver","outputs":[{"name":"","type":"address"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"owner","outputs":[{"name":"","type":"address"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"label","type":"bytes32"},{"name":"owner","type":"address"}],"name":"setSubnodeOwner","outputs":[],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"ttl","type":"uint64"}],"name":"setTTL","outputs":[],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"ttl","outputs":[{"name":"","type":"uint64"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"resolver","type":"address"}],"name":"setResolver","outputs":[],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"owner","type":"address"}],"name":"setOwner","outputs":[],"payable":false,"type":"function"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":false,"name":"owner","type":"address"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":true,"name":"label","type":"bytes32"},{"indexed":false,"name":"owner","type":"address"}],"name":"NewOwner","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":false,"name":"resolver","type":"address"}],"name":"NewResolver","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"node","type":"bytes32"},{"indexed":false,"name":"ttl","type":"uint64"}],"name":"NewTTL","type":"event"}]);
    var ens = ensContract.at('0x112234455c3a32fd11230c42e7bccd4a84e02010');
    var resolverContract = eth.contract([{"constant":true,"inputs":[{"name":"node","type":"bytes32"}],"name":"addr","outputs":[{"name":"ret","type":"address"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"node","type":"bytes32"},{"name":"kind","type":"bytes32"}],"name":"has","outputs":[{"name":"","type":"bool"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"node","type":"bytes32"},{"name":"addr","type":"address"}],"name":"setAddr","outputs":[],"payable":false,"type":"function"},{"inputs":[{"name":"ensAddr","type":"address"}],"type":"constructor"},{"payable":false,"type":"fallback"}]);
    var resolver = resolverContract.at('0x71e122fc87aa184b966dfaaa81f9f37f45da9bae');

and a function for turning human names into ENS hashes:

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

Tell the ENS registry to use the public resolver for your name:

    ens.setResolver(namehash('myname.eth'), resolver.address, {from: eth.accounts[0]);

Once that transaction is mined, tell the resolver to resolve that name to your account:

    resolver.setAddr(namehash('myname.eth'), eth.accounts[0], {from: eth.accounts[0]});

...or any other account:

    resolver.setAddr(namehash('myname.eth'), '0x1234...', {from: eth.accounts[0]});

If you want, create a subdomain and do the whole thing all over again:

    ens.setSubnodeOwner(namehash('myname.eth'), web3.sha3('foo'), eth.accounts[1], {from: eth.accounts[0]});
    ens.setResolver(namehash('foo.myname.eth'), resolver.address, {from: eth.accounts[1]});
    ...

## Documentation

 - [[Registering a name with the auction registrar|Registering-a-name-with-the-auction-registrar]]
 - [[Registering a name with the FIFS registrar|Registering-a-name-with-the-FIFS-registrar]]
 - [[Interacting with the ENS registry|Interacting-with-the-ENS-registry]]
 - [[Deploying your own ENS instance|Deploying-ENS]]

## Resources

 - [EIP137 - Ethereum Name Service](https://github.com/ethereum/EIPs/issues/137)
 - [EIP162 - Initial ENS Registrar Specification](https://github.com/ethereum/EIPs/issues/162)
 - [Javascript library for ENS](https://www.npmjs.com/package/ethereum-ens)
 - [Nick's talk on ENS at DevCon 2](https://www.youtube.com/watch?v=pLDDbCZXvTE)
 - [DevCon 2 talk slides](https://arachnid.github.io/devcon2/#/title)