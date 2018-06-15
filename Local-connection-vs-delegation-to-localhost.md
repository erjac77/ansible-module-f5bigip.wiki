## Local Connection vs delegation to localhost

You need to know when to use `connection: local` and `delegate_to: localhost`.

### What's the difference?

* `connection: local` runs your entire playbook **play** locally
* `delegate_to: localhost` runs a specific **task** on the localhost

### Which one to use?

If your play contains only F5 BIG-IP hosts, it make sense to use `connection: local` keyword on your entire play.

However, if your play mixes remote hosts (like F5 BIG-IP systems and Web Servers), it make sense to use `delegate_to: localhost` keyword on your F5 BIG-IP tasks.
