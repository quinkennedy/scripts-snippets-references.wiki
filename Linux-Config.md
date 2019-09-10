* Hostname resolution
  - Samba is a cross-platform file server that also publishes the computer's hostname so you can then use `mycoolpc.local` instead of 183.44.57.89
  - `sudo apt-get -y install samba`
    * enable support for _wins_ and/or _netbios_ if it asks
* Launch stuff at startup
  - `sudo systemctl edit SERVICE_NAME.service --force --full`
  - fill the file with...
    ```
    [Unit]
    Description=WHATEVER

    [Service]
    Type=simple
    ExecStart=PATH TO EXECUTABLE, TRY NOT TO RELY ON PATH RESOLUTION

    [Install]
    WantedBy=multi-user.target
    ```

