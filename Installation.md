# HA Addon

Add the repository URL under **Supervisor → Add-on store → ⋮ → Manage add-on repositories**:

    https://github.com/asosnovsky/Shortumation

It should now appear in your `Add-on Store` and you should be able to install it!


# Containerized / HA Core

Take a look at the [example](https://github.com/asosnovsky/Shortumation/tree/main/example/containerized) folder for a complete example of how to run this.

The guide below assumes you use [`docker compose`](https://docs.docker.com/compose/) to run, however the same steps can be replicated using kubernetes or just using `docker`. Additionally, if you are using HA Core, you will still need docker to run this addon.

## Step 1 - Define the image

Shortumations is deployed via different images that are built against different cpus. Define your container in the following way:

```yaml
shortumation:
    image: "asosnovsky/shortumation-${ARCH}:${SHORTUMATIONS_VERSION}"
```

- Where ${ARCH} can be one of:

  - aarch64
  - amd64
  - armhf
  - armv7
  - i386

  For example a raspberry pi 4 arch would be `armv7` while a common x86 machine would use the `amd64`.

- Where ${SHORTUMATIONS_VERSION} can either be `latest` (not recommended) or the current latest version ![GitHub release (latest by date)](https://img.shields.io/github/v/release/asosnovsky/Shortumation?label=&style=platsic) .

## Step 2 - Mount Config Folder

Assuming you've mounted your home-assistant `/config` folder to a volume called `ha_config`, include this volume to Shortumation by mounting it in the same way. I.e.


```yaml
shortumation:
    image: "asosnovsky/shortumation-${ARCH}:${SHORTUMATIONS_VERSION}"
    volumes:
      - ha_config:/config
```

If you are using HA Core simply replace `ha_config` above to the location of the `/config` folder in your host system (i.e. `/home/myuser/.homeassistant/config:/config` ).

## Step 3 - Adding a Long-lived token (optional)

While this step is not required, it is really encouraged, as without it Shortumation cannot do the following:

- Reload automations after editing
- Populate autocomplete fields (this includes a lot)
- Manually trigger automation via the UI (WIP)
- Get a trace of automation's history (WIP)

In HA, go to an admin users profile by login as them and selecting their profile:

![image](https://user-images.githubusercontent.com/7451445/180313576-6efb5acc-b94c-4e4e-84b8-6669734b4b43.png)


Then scroll all the way to the bottom where you see "Long Lived Access Token"

![image](https://user-images.githubusercontent.com/7451445/180313958-9f8f3e70-9430-4a42-a0eb-7512119d3422.png)

Create a token called "Shortumation" and copy it (it will disapper once you close the popup)

![image](https://user-images.githubusercontent.com/7451445/180314095-5f02efd1-744c-4c61-9b74-1d3ef7b3fc24.png)

Add this token as following to your Shortumation container, and add a reference to your homeassistant websocket port:



```yaml
shortumation:
    image: "asosnovsky/shortumation-${ARCH}:${SHORTUMATIONS_VERSION}"
    ...
    network_mode: host
    environment:
      - SUPERVISOR_TOKEN=<<YOUR TOKEN HERE>>
      - HASSIO_WS=ws://0.0.0.0:8123/api/websocket
```

*Please note that if you've setup your networking stack to something other than `host` or are using some other `port` you will need to set the `HASSIO_WS` variable accordingly. Please note that `network_mode: host` needs to be set in order for Shortumation to be able to communicate with HA over `0.0.0.0`.

## Step 4 - Set Port (Optional)

By default Shortumation runs on port `8000`, if you want to change this (and are running in `host` network) then set the following environment variable:

```yaml
shortumation:
    image: "asosnovsky/shortumation-${ARCH}:${SHORTUMATIONS_VERSION}"
    ...
    environment:
      ...
      - PORT=<<SOME OTHER PORT>>
```


## Step 5 - Open the browser and start coding :D

Go to [http://localhost:8000](http://localhost:8000) (or whatever port you set in step 4) and start coding! 



