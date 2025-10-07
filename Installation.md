### Option 1: One-liner script

If you don’t want to do all of installation manually, use my script:

‼️ Backup your `~/dotfiles` if you already have existing configurations

```bash
curl -fsSL https://raw.githubusercontent.com/phucisstupid/dotflow/main/nix.sh | sh -s
```

> See the script here: [nix.sh](https://github.com/phucisstupid/dotflow/blob/main/nix.sh)

### Option 2: Manual setup

1. [Install Nix](https://github.com/DeterminateSystems/nix-installer)
2. Clone `dotfiles`:

```bash
git clone --depth 1 https://github.com/phucisstupid/dotfiles
```

4. Use command `hostname -s` to find your host name
5. Create a host at [configurations/`<system>`/`<hostname>`](./configurations)
6. Update [config.nix](./config.nix)
7. Go to `dotfiles` path and run:

```bash
nix run
```
