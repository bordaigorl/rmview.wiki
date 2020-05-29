The version of rMview made to work with a VNC server can be found at the `vnc` branch of this repository.

The main steps required to make it work are:

1. Install the Twisted dependency with pip

       pip install twisted

2. Install [rM-vnc-server](https://github.com/peter-sa/rM-vnc-server) on the remarkable

    - download the prebuilt binaries of [rM-vnc-server](https://github.com/peter-sa/rM-vnc-server/releases/download/v0.0.1/rM-vnc-server) and [mxc_epdc_fb_damage](https://github.com/peter-sa/mxc_epdc_fb_damage/releases/download/v0.0.1/mxc_epdc_fb_damage.ko)
    - copy them on the remarkable

          scp rM-vnc-server REMARKABLE_ADDRESS:rM-vnc-server
          scp mxc_epdc_fb_damage.ko REMARKABLE_ADDRESS:mxc_epdc_fb_damage.ko
          ssh REMARKABLE_ADDRESS chmod +x rM-vnc-server

Now you should be able to run rMview (`vnc` version).