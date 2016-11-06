Welcome to the wifi-connect- wiki!
#  project objective and what you expect to see.# 
Answer: the objective is that the Raspberry Pi could connect to the TUsercewireless network by setting. I expect to see that my Raspberry Pi could connect to the wifi.
#  components needed.#
Answer: * Hardware: 1. Mac os based computer
                   1. Raspberry Pi
                   1. USB TO serial cable
        * Software: 1. USB-serial driver
                  1. Terminal (installed in Mac os)
# setup procedure.# 
Answer: 1. connect the Raspberry Pi to the computer by using USB-serial cable. And log in the account with username Pi and password raspberry.
        2. type the code cd /etc/wpa_supplicant/ and press Enter and type ls in the next sentence. 
        3. type the code sudo nano wpa_supplicant.conf to open the file 
        4. open a new terminal window that types the code echo –n password | iconv –t UTF-16LE | openssl md41 to find the hash value of the TUsercewireless and copy the hash value. Then paste this value to replace the old one and type yourself's TUid.
        5. type the code sudo reboot to restart the Raspberry Pi then you could find the new IP address based on your TUid.
        6. After restart type ifconfig and copy the new IP address   
# summary and FAQS.# 
Answer: Summary: the main procedure of setting TUsercewireless is to use wpa_supplicant.config file to change to your TUid and the hash value of the password of the TUsercewireless.
        FAQS: what is the hash value?
              answer:the hash value is just like the id of the file. hash value used to apply in encryption and verify the file 