Use our shared configuration files:

    echo -e "\nsource /mnt/research/quantgen/tools/configfiles/bash/bashrc" >> ~/.bashrc
    echo -e "\nsource /mnt/research/quantgen/tools/configfiles/bash/bash_profile" >> ~/.bash_profile

Currently, these files
- add our own modules to the HPCC module system
- automatically load software commonly used in the lab (e.g., R, PLINK), and
- make new files writable to the group to allow for better collaboration.

To run R simply type `R`.
To run PLINK simply type `plink`.

For other installed software check the `module avail` output.