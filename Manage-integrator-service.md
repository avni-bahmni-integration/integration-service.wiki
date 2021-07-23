### Start, stop service
`systemctl [start/stop/restart] abi.service`

### Check errors in bugsnag
- Login to `https://app.bugsnag.com`
- Emails will also be sent to the email registered in above account

### Check logs
- Directory: `/var/log/abi`

### Configuration of the background service
- Check `/root/source/abi-host/start-ab-integrator.sh`
- It contains schedule, server configuration
