## From Windows
Things you will need first:
- [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download)
- The [latest motioneyeos](https://github.com/ccrisan/motioneyeos/releases) image
- [Notepad++](https://notepad-plus-plus.org/download/v7.4.2.html)

1. Download the lates motioneyeos image
2. Extract the image to your hard drive (using Winzip, 7Zip, etc.)
3. Write the image to your uSD card using Win32DiskImager
4. DO NOT EJECT THE SD CARD yet.
5. Open Windows Explorer and browse to your drive containing the uSD card, You should see files such as:

 >bootcode.bin

 >loader.bin

 >start.elf

>kernel.img

>cmdline.txt


6. Right-click in the right window pane and select "New Text Document"
7. Now, right click on this file and rename it `wpa_supplicant.conf`
8. Once again, right click on this file and select 'Edit with Notepad++'
9. Make sure you set the EOL conversion to UNIX LineFeeds (Edit-->EOL Conversion-->Unix LF)
10. Paste the following contents into your blank file (obviously changing the ssid and psk to match yours):

        country=us
        update_config=1
        ctrl_interface=/var/run/wpa_supplicant
        
        network={
         scan_ssid=1
         ssid="MyWiFiSSID"
         psk="S3cr3tp@$$w0rc|"
        }

11. Save the file
12. Eject your uSD card safely
13. Insert this uSD card into your Pi Zero W
14. (Optional) Attach your USB camera
15. Apply power to the Zero
16. If you have a monitor attached to the Zero, you should see the wireless network service starting, wpa_supplicant being read and 'brcmfmac Done'
17. Shortly, you should see your IP address being displayed along with your gateway and DNS servers
18.  Using your favorite browser, browse to the IP address that was displayed and log in to Zero using the default motioneyeos credentials of: admin / [blank password]
19. You can shut down the motioneye os remotely by select the advanced settings-->shutdown

If you do not have a display attached to your zero, you can use nmap to scan your home network for any new devices / ip's.  Look for one labeled "(Raspberry Pi Foundation)"

## From Linux
1. Mount uSD card
2. Copy the `wpa_supplicant.conf` file to `/boot`
3. Unmount