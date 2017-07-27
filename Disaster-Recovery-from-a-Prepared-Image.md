# How to prepare an AMI (or equivalent) for near-instant disaster recovery

1. Follow the "how to bring up a replacement" instructions on a new EC2 (or equivalent) instance

1. Save the EC2 image to an AMI (or equivalent) for later restoration.

   You can periodically create an EC2 instance from the AMI and update it by restoring a recent backup as in the disaster recovery procedure.  You should also apply Ubuntu security updates (apt-get update), and update SSL certificates as they expire.

# How to bring up an EC2 (or equivalent) from an AMI

1. This can be done via the command line, or via the AWS (or equivalent) console.

   Assuming you have an AMI created using the instructions above, create an EC2 instance from the AMI and restore the last backup.

# How to pre-build FFMPEG to speed up creating an image

1. Create an Ubuntu 14.04 x86_64 virtual machine, as in the recovery instructions.

1. Install git and clone the bbb-install repository

1. Run

   ````shell
   ./install_ffmpeg.sh -y
   ````

   and wait for FFMPEG to build

1. Copy the Debian packages from /usr/local/src/ffmpeg*/.. to your backup location

1. Now create a new virtual machine and follow the recovery instructions, with these differences:

   * Immediately after creating the machine, copy the FFMPEG Debian packages onto the machine and install them using

   ````shell
   sudo dpkg -i /home/ubuntu/ffmpeg*.deb  # Install fails
   sudo apt-get update # Install dependencies
   sudo dpkg -i /home/ubuntu/ffmpeg*.deb  # Successful install
   ````

   * When running bbb-install, pass the -p bogus:bogus flag to prevent rebuilding FFMPEG from scratch. (bbb-install should detect that FFMPEG is already installed and the desired version, but it does not.)

You could also create your own PPA and put the build .deb files on your PPA.
