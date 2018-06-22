A quick start guide addressing some common use cases for running [OWASP ZAP](https://github.com/zaproxy/zaproxy) in daemon mode. 

# Starting ZAP from the command line

## Starting ZAP as a daemon
Starting ZAP as a daemon.  
```bash
$ZAP_INSTALLATION_DIR/zap -daemon -config api.disablekey=true -port 11000
```

## Starting ZAP with a named session
Naming a session for future use.
```bash
$ZAP_INSTALLATION_DIR/zap -daemon -config api.disablekey=true -port 11000 -dir $PATH_TO_SESSION -newsession $SESSION_NAME
```

## Starting ZAP referencing an existing session
Referring to a pre-saved session. 
```bash
$ZAP_INSTALLATION_DIR/zap.sh -daemon -config api.disablekey=true -port 11000 -dir $PATH_TO_SESSION -session $SESSION_NAME
```

# References
- [ZAP command line arguments](https://github.com/zaproxy/zap-core-help/wiki/HelpCmdline)