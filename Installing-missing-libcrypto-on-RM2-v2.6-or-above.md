There is a known issue with reMarkable 2, firmware update 2.6 and above:
a missing library on the tablet will make rmView fail to load.

As a workaround until a better solution is published, you can simply copy the library to the tablet.
To do so:

### Using `scp` and `ssh`

- Download the [library here](https://github.com/bordaigorl/rmview/releases/download/v2.1/libcrypto.so.1.0.2)
- copy it to the tablet by connecting it via USB and running

      scp libcrypto.so.1.0.2 root@10.11.99.1:/usr/lib/
      ssh root@10.11.99.1 chmod +x /usr/lib/libcrypto.so.1.0.2

- reboot the tablet for good measure
- run rmView and check that it works.

### Using `PuTTY` or just `ssh`

Connect to the tablet ([see here](https://remarkablewiki.com/tech/ssh)) and run

    cd /usr/lib
    wget https://github.com/bordaigorl/rmview/releases/download/v2.1/libcrypto.so.1.0.2
    chmod +x libcrypto.so.1.0.2

The first command goes to the right installation directory.
The second downloads the library, so make sure your tablet is connected to the internet.
The third makes the library executable.

Disconnect, then reboot the tablet for good measure.
Then try connecting again with rmview.

### Using WinSCP

- Download the [library here](https://github.com/bordaigorl/rmview/releases/download/v2.1/libcrypto.so.1.0.2)
- Connect to the tablet via [WinSCP](https://winscp.net/eng/index.php)
- Navigate to `usr` and then `lib`
- copy the `libcrypto.so.1.0.2` there
- on WinSCP select the `libcrypto.so.1.0.2` file you just uploaded and click on change properties. Make sure the `X` permissions are all checked
- close WinSCP and reboot the tablet for good measure
- reconnect with rmview


