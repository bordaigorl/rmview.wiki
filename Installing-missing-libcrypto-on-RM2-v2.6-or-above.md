There is a known issue with reMarkable 2, firmware update 2.6 and above:
a missing library on the tablet will make rmView fail to load.

As a workaround until a better solution is published, you can simply copy the library to the tablet.
To do so:

- Download the [library here](https://github.com/bordaigorl/rmview/releases/download/v2.1/libcrypto.so.1.0.2)
- copy it to the tablet by connecting it via USB and running

      scp libcrypto.so.1.0.2 root@10.11.99.1:/usr/lib/
      ssh root@10.11.99.1 chmod +x /usr/lib/libcrypto.so.1.0.2

- run rmView and check that it works