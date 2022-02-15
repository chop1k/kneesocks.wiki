## Location

All configuration for kneesocks located in /etc/kneesocks directory. It can contain 3 files:

* config.json - config of socks server.
* test-server-config.json - config for test server, which used in testing.
* e2e.json - configuration for e2e tests.

## Socks server configuration reference

Config file root consist of:

* Tcp - Tcp configuration, here you specify bind address of tcp server, port, deadlines, etc.
* Udp - Udp configuration, here you specify bind address of udp server, port, deadlines, etc.
* SocksV4 - Socks version 4 configuration, here you specify configuration specific for socks v4.
* SocksV4a - Socks version 4a configuration, here you specify configuration specific for socks v4a.
* SocksV5 - Socks version 5 configuration, here you specify configuration specific for socks v5.
* Log - Logging configuration, here you specify what to log, where to log, how to log, etc.

Examples of prepared configuration located in examples/kneesocks directory. It also contains docker-compose files and other data.

### `Tcp.Bind.Address: string`

Specify tcp address to which tcp server will bind.

To listen only for ipv4 tcp connections specify "127.0.0.1" like below.

```json
{
    "Tcp":{
        "Bind":{
            "Address": "127.0.0.1"
        }
    }
}
```

To listen only for ipv6 tcp connections specify local ipv6 address line below.

```json
{
    "Tcp":{
        "Bind":{
            "Address": "[::1]"
        }
    }
}
```

To listen for both ipv4 and ipv6 tcp connections specify empty string like below.

```json
{
    "Tcp":{
        "Bind":{
            "Address": ""
        }
    }
}
```

### `Tcp.Bind.Port: uint16`

Specify port to which server will bind. According to [wiki](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers) default port for socks servers is `1080`, so we recommend using this number.

```json
{
    "Tcp":{
        "Bind":{
            "Address": "",
            "Port": 1080
        }
    }
}
```

### `Tcp.Buffer.ClientSize: uint`

Specify length of buffer, which will be used in reading data from client. Default value is `512`, we don't recommend use value less than 256, because low values will decrease server performance. Just like a too big values.

```json
{
    "Tcp":{
        "Bind":{
            "Address": "",
            "Port": 1080
        },
        "Buffer": {
            "ClientSize": 512
        }
    }
}
```

### `Tcp.Buffer.HostSize: uint`

Specify length of buffer, which will be used in reading data from host. Default value is `512`, we don't recommend use value less than 256, because low values will decrease server performance. Just like a too big values.

```json
{
    "Tcp":{
        "Bind":{
            "Address": "",
            "Port": 1080
        },
        "Buffer": {
            "ClientSize": 512,
            "HostSize": 512
        }
    }
}
```

## Test server configuration reference

## E2e tests configuration reference