***Please note:* There is now a new project [PlusUltra](https://github.com/phase4ground/PlusUltra), which is a ready-to-build version of the BSP code and gnuradio. Consider trying that instead.**

These are some very raw notes on how to add a bitbake recipe to Petalinux to enable gnuradio. Please flesh out and improve!

* We are going to add a new Yocto layer to Petalinux, which will tell Yocto how to build gnuradio. Luckily for us,  @balister has defined such a layer already, which we can use. 
* Change directory to `<proj_root>/project-spec`. 
* Run `git clone https://github.com/balister/meta-sdr.git`. (FIXME: if the `<project_root>` itself lives in git, this should be a git submodule). This will download the code for the gnuradio layer.
* Change into the `meta-sdr` directory that was just cloned.
* The meta-sdr repository contains a number of branches for the different versions of Yocto. Hence, we need to make sure we select the right branch that matches the version used by PetaLinux, which is called "rocko". Hence we switch to the rocko branch by running `git checkout rocko`
* Run `petalinux-config`
* Select "Yocto settings -> User Layers ->"
* Add the setting `${proot}/project-spec/meta-sdr`
* Exit out of the configuration screen, saving when prompted. 
* Verify by viewing the file in `<proj_root>/build/conf/bblayers.conf`. This should have a line at the end that refers to the meta-sdr directory.
* Using your favourite editor, add a line to `<proj_root>/project-spec/meta-user/recipes-core/images/petalinux-image.bbappend` that says 
`IMAGE_INSTALL_append = " gnuradio"`. Note the leading whitespace, which is significant.
* Run `petalinux-config -c rootfs`
* Select user packages -> gnuradio (NEW)
* Run `petalinux-build`. This is going to take a while.
* Once the build finishes, re-deploy the root file system, which now should contain a build of gnuradio.

For detailed instructions from Xilinx on how to customize the Petalinux rootfs, see 
[chapter 7 of UG1144](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_2/ug1144-petalinux-tools-reference-guide.pdf#G9.364401).
 