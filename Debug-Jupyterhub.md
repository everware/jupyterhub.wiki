To debug jupyterhub, launch it using ```jupyter_config.py``` with the following values set : 
```bash
# Set the log level by value or name.
c.JupyterHub.log_level = 'DEBUG'
...
# Enable debug-logging of the single-user server
c.Spawner.debug = True
...
# Enable debug-logging of the single-user server
c.LocalProcessSpawner.debug = True
```

All logs will appear in console