## States Failing due to Network Issues

If you get error messages such as `Temporary failure in name resolution` when applying a state on a template, the reason is likely because templates don't have a direct access to the network by default.

The only way to get around these issues at the moment is to:

1. Start the targetted template(s) manually
2. Select `sys-firewall` as NetVM (or any other NetVM of your choice)
3. If possible, restrict the outgoing internet connections (example: `github.com` using HTTPS/TCP)
4. Apply the desired state(s)
5. Undo step 2