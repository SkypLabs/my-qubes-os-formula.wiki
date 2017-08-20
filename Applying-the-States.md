## Applying all the States

To apply all the states contained in the formula (from dom0's console) :

    sudo qubesctl --all state.highstate

## Selecting your target(s)

You can specify your targets with the `--targets` option (comma separated list) :

    sudo qubesctl --targets custom-untrusted,custom-work state.highstate

Note that dom0 is always targeted except if you use the `--skip-dom0` option. Also, if you don't use neither the `--all` nor the `--targets` option, only dom0 will be targeted.