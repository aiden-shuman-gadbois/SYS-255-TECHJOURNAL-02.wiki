You can secure SSH root access on the RockyOS by accessing the /etc/ssh/sshd_config file, then making sure it says no in the "permitrootlogin" path. along with the /etc/ssh/sshd_config.d/01-permitrootlogin.conf. 

You must then restart sshd "systemctl restard sshd"

And ta-dah

"/var/log/btmp" is a binary log file that records unsuccessful login attempts in general, while "journalctl -u sshd" displays logs specifically for openSSH service