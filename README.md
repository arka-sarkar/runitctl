This is one script to enable, disable, start, stop, restart and see status of the service.

Usage: ```runitctl [command] [service]```

Commands:
  enable: enables the service.
  disable: disables the service.
  start: starts the service.
  stop: stops the service
  restart: restarts the service.
  status: sees the status of the service.

NOTE: In runit, enabling a service starts the service after some time. You can't start/stop a service unless the service is enabled.
Disabling a service stops the service after some time.
