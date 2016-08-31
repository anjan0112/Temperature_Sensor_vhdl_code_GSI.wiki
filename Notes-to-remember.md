## Some important notes

1) If ping from user does not work and works only as root, then do the following:

`ls -l `which ping`` to check the access given to all users including root.

If `-rwsr-xr-x 1 root root 30856 2007-07-06 02:40 /bin/ping` is the output of the previous command then the access to ping is given to all the user. If this is not the output then run `sudo chmod u+s `which ping`` to give access to all users to ping.
