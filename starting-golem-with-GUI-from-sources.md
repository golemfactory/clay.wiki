# get sources
```
git clone https://github.com/golemfactory/golem.git
git clone https://github.com/golemfactory/golem-electron.git
```

# Run Golem Node
In golem dir

```
python3 golemapp.py [--mainnet] [--password <pass>] [--accept-terms]
```

# Run GUI

In golem-electron dir

1. Start GUI Server

```
npm run start:app
```

2. Start GUI app

```
npm run start[:mainnet]
```

# Closing
When closing hit CTRL+C but be sure to do it in backward order: GUI App first, GUI server then, Node at end.

# Troubleshooting
* In case you encounter an error trying to run the app with a specific version of NodeJS, you may consider using Node Version Manager: https://github.com/creationix/nvm