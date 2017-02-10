# eCryptfs and mounting inside your home directory

With eCryptfs, your home directory isn't mounted at boot but when you login

If you mount a partition as a subdirectory under home, this mount disappears (but is still visible in `mount`)

Instead, mount the partition somewhere else; e.g. '/srv/<partition name>', and symlink it to the correct place.

*Warning*

Of course this means that your partition isn't protected by eCryptfs. Duh.