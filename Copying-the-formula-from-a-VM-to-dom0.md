As specified in the [official documentation](https://www.qubes-os.org/doc/copy-from-dom0/), there should normally be few reasons to copy files from a VM to dom0. However, if we want to be able to use a Salt formula to set up our Qubes OS environment, we need to get access to these files from dom0. And this task can become very tedious as the command line specified in the documentation for copying files from VMs to dom0 can't be used to copy a complete folder in one go.

Here is one way to circumvent the problem (from dom0's console) :

    files=$(qvm-run --pass-io <VM containing the formula> 'ls <folder containing the formula>')
    for file in $files; do
        qvm-run --pass-io <VM containing the formula> "cat <folder containing the formula>/$file" > $file
    done

This method is used by [this script](https://github.com/SkypLabs/my-qubes-os-formula/blob/master/copy-from-vm-to-dom0.sh).