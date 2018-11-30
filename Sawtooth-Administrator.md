# Hyperledger Sawtooth Administrator

## Install – 10%

### Install Sawtooth packages

* Add the Repository Key

  `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 8AA7AF1F1091A5FD`

* Add the Repository to APT List

  `sudo add-apt-repository 'deb [arch=amd64] http://repo.sawtooth.me/ubuntu/bumper/stable xenial universe'`

* Update the Repository Cache

  `sudo apt-get update`

* Install Sawtooth

  `sudo apt-get install -y sawtooth`


### Start component services



### Generate keys

Generate your user key for Sawtooth

User Specific keys

`sawtooth keygen`

Generate the Root Key for the Validator

`sudo sawadm keygen`

### Register validator

`sudo sawtooth-validator`

### Configure peering



### Verify install and fix if necessary

`dpkg -l '*sawtooth*'`

### Connect transaction processor to validator

`setting-tp --connect tcp://localhost:4004`

### Create genesis block

By default (if no options are specified), the sawset genesis command uses the key of the current user (you).

`sawset genesis`

`sudo sawadm genesis config-genesis.batch`

### Verify system meets hardware requirements



## Configuration – 25%

### Configure validator peering and network

Static Peering

`sudo sawtooth-validator --peering static --peers tcp://127.0.0.1:4004`

Dynamic Peering

`sudo sawtooth-validator --peering dynamic --peers tcp://127.0.0.1:4004`

### Configure consensus

### Configure logging

Look at /etc/sawtooth/log_config.toml

### Configure REST API



### Configure layer 3 network ports/firewall

### Configure metrics

### Configure transaction processor endpoint

### Configure systemd services

### Choose parallel / sync scheduler

### Configure storage paths

### Configure Sawtooth CLI

## Permissioning, Identity Management, and Security – 20%

### Identify network ID / system / peer ID

### Permission a transaction processor

### Policy management

### Validator registration

### System permissions

### Configure validator local policy file

### Validator key permissioning


### Role management: transactor roles

### Role management: network roles

### Configure transactor permissions

### Secure connections between components

### Use a proxy server to authorize the REST API

### Securing connecting between validators

### Manage validator keys and secrets

### ## Lifecycle – 25%

### Create new network


### Joining an existing network

### Remove validator node from the network

### Rejoin network after network failure

### Restart validator after crash or maintenance

### Restart components after crash or maintenance


### Add new transaction processor


### Changing consensus mode

### Change network configuration


### Update Sawtooth software

### Update transaction processor version

## Troubleshooting – 20%

### Troubleshoot network communication

### Troubleshoot REST API

### Troubleshoot consensus

### Troubleshoot transaction processor

### Identify and resolve chain fork

### Fix validator

### Enable Sawtooth monitoring

### Monitor network topology

### Troubleshoot deployment


### Troubleshoot resource constraints