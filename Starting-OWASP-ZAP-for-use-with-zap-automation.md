This page only addresses the command line options required to start [OWASP ZAP](https://github.com/zaproxy/zaproxy) to achieve the following:
- proxying UI Journey tests via ZAP running in daemon mode 
- capturing traffic proxied through ZAP in named session
- starting ZAP referencing a named session

A more comprehensive list of ZAP command line options can be found in the [zaproxy project](https://github.com/zaproxy/zap-core-help/wiki/HelpCmdline)

Information on downloading and installing OWASP ZAP can be found [here](https://github.com/zaproxy/zaproxy/wiki/Downloads).

# Starting ZAP from the command line
Each of the below commands include the option `-config api.disablekey=true`.  The zap-automation tool is only intended for local use against locally running services, and therefore doesn't yet support providing an api key so we always disable this feature. 

## Starting ZAP without capturing the session
If you don't wish to preserve the ZAP session as a baseline for launching an attack with the zap-automation tool, run the following:
 
```bash
$ZAP_INSTALLATION_DIR/zap.sh -daemon -config api.disablekey=true
```

ZAP's daemon mode will launch the proxy on port 11000 by default.  Go [here](wiki/Configure-WebDriver-to-proxy-via-OWASP-ZAP) for info on how to configure WebDriver to proxy via ZAP. 

## Starting ZAP to capture a named session
You can define the session location with `-dir` and name with `-newsession`:

```bash
$ZAP_INSTALLATION_DIR/zap.sh -daemon -config api.disablekey=true -dir ~/my-zap/session -newsession my-new-session
```

The following files being created in `~/my-zap/session`
```
my-new-session.session
my-new-session.session.backup
my-new-session.session.data
my-new-session.session.log
my-new-session.session.properties
my-new-session.session.script
```

## Starting ZAP referencing an existing session
To reference an existing session like the one created in the previous step, you can provide its location with `-dir` and name with `-session`:
 
```bash
$ZAP_INSTALLATION_DIR/zap.sh -daemon -config api.disablekey=true -dir ~/my-zap/session -session my-new-session
```

Note that omitting the `-dir` command will result in your session being created in ZAP's default location. 