I must admit I like node better, it's more like proper programming, instead of massive magical frameworks everything I've encountered are just nice and tidy libraries.

# Configure environment
* Proxy:
```bash
npm config set proxy http://fernandog:myPassword@10.1.10.15:8080
npm config set https-proxy http://fernandog:myPassword@10.1.10.15:8080
npm config set strict-ssl false

```

# Package Management
```bash
#list global packages (without it's dependencies)
npm list -g --depth=0
```

# Projects
## New project
```bash
git init
npm init
```

# Visual Studio Code
## Settings
* Install Syncing
```
upload
download
```