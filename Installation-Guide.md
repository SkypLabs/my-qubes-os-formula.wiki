## Downloading the Formula

This formula is designed to be used on a Qubes OS. Since every application runs inside a VM in Qubes OS, the formula has to be downloaded by a VM and then copied to dom0.

You can download the formula via either Git or HTTPS :

* Using Git :

        git clone git@github.com:SkypLabs/my-qubes-os-formula.git

* Using [HTTPS](https://github.com/SkypLabs/my-qubes-os-formula/archive/master.zip) :

        wget https://github.com/SkypLabs/my-qubes-os-formula/archive/master.zip
        unzip master.zip

## Copying the Formula to dom0

Once the formula downloaded, you need to copy it to dom0. The method is described on [this page](https://github.com/SkypLabs/my-qubes-os-formula/wiki/Copying-the-formula-from-a-VM-to-dom0).

## Enabling the Top File

The formula is composed of a top file and several states. Before being able to use the formula, you need to enable the top file (from dom0's console) :

    sudo qubesctl top.enable my-config

## Using the formula

[This page](https://github.com/SkypLabs/my-qubes-os-formula/wiki/Applying-the-States) describes how to use the formula.