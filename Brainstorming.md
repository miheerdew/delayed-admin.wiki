## Better implementation ##
In search of a better implementation, [a question](https://codereview.stackexchange.com/q/162129/137640) as asked on code-review.

This seems to be a better and simpler implementation.

- Create a group called `delayed-admin` and add sudoers entry allowing `delayed-admin` group to run `/usr/sbin/delayed` as root.
- `/usr/sbin/delayed` reads a delay from a config file and executes the command given as argument.
- The usage is then the following: `my-admin` adds himself to the `delayed-admin` group, and removes himself from `admin` group. The the subsequent usage is `sudo delayed` or `sudo delayed command`
- Coded in [this answer](https://codereview.stackexchange.com/a/162686/137640)