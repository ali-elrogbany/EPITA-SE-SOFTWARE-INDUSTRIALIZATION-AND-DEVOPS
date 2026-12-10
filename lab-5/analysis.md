# Unsafe Settings

## privileged: true

This setting gives all Linux capabilities and access to the host's devices. This means that if anyone is able to inject code into the server, it can mount the host disk or load kernel modules on it.

## user: "0"

With privileged: true, this essentially gives root access on the host machine since it gives root access to the container. Even if the privileged attribute was false, the attacker can still modify the whole container filesystem and use root-only capabilities.

## 3306:3306

Without specifying an IP, Docker binds to 0.0.0.0. This means that the database is reachable from your whole network, or the internet on a public host. The correct thing is to not expose it or bind it to 127.0.0.1:3306:3306.

## DB_PASSWORD and MYSQL_ROOT_PASSWORD

Both passwordds use the same value, which means that the app connects to MySQL as root. The app should use its own account with privileges only on its own schema. Additionally, it is better to use environment variables and not commit the root database password.
