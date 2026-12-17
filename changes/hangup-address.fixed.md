- **Closing the terminal `agentbus up` runs in stops it cleanly.** The hangup
  (SIGHUP) ended the process before it stopped the service, and left the
  address file, so `agentbus open` sent the token to whatever next listened on
  that port. It now stops as on Ctrl-C or SIGTERM.
