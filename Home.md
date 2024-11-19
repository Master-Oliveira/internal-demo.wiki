Welcome to the internal-demo wiki!
```mermaid
architecture-beta
    group api(cloud)[API]

    service db(database)[Database] in api
    service disk1(disk)[Storage] in api
    service disk2(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db
```

image from drawio
![Drawio demo](https://github.com/Master-Oliveira/internal-demo/blob/feature/workflows/Untitled%20Diagram.drawio.svg)