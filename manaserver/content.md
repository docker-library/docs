# What is Mana Server?

Mana Server is a self-hosted library for manga, comics and ebooks. Use the web console to browse series, manage private folders and pair Mana Reader devices. Readers can download books for offline reading and sync their progress when they reconnect.

%%LOGO%%

# How to use this image

```console
$ docker pull %%IMAGE%%
```

This downloads the server. To start it, you need an Ollama API endpoint reachable from the container over a trusted network. Mana Server checks `/api/tags` at startup and during health checks. An empty model list is valid.

## Start an empty library

This example assumes an existing Docker network named `library` where the Ollama service is reachable at `http://ollama:11434`. Set `OLLAMA_HOST` to your service's HTTP address if it differs.

```console
$ docker run -d --name manaserver --network library \
    -e OLLAMA_HOST=http://ollama:11434 \
    -p 127.0.0.1:49737:49737 \
    -v manaserver-data:/data \
    %%IMAGE%%
```

Once the container is healthy, check the library and request a one-time administrator code.

```console
$ docker exec manaserver /manaserver status
$ docker exec manaserver /manaserver login
```

Open `https://127.0.0.1:49737` on the Docker host. Compare the browser certificate's SHA-256 fingerprint with the terminal output before entering the one-time code. The code expires after five minutes. Administrators can access private books.

## Add books

Import books from **Connections** or mount an existing directory read-only at `/books`. Paired readers can see books under `/books` by default. Use a separate read-only mount at `/private` for books that require explicit access. The server runs as UID and GID 10001 and needs read access to mounted books.

Keep the `/data` volume when replacing the container. It stores imported books, device pairings, access rules, server identities and reading progress.

## Pair a reader

To allow pairing on a trusted local network, add `-p 192.168.1.20:49736:49736 -e READER_IP=192.168.1.20` to the run command before the image name. Replace both addresses with the Docker host's LAN IPv4 address. Keep both ports off the public internet.

Choose **Devices** in the web console and select **Pair reader**. New readers require approval by default. See the [Mana Server guide](https://github.com/ManaReader/ManaServer/blob/main/docs/headless-linux.md#pair-mana-reader) for pairing and private delivery.
