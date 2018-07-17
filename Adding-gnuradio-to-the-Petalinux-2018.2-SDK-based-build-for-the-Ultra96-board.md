These are some very raw notes on how to add a bitbake recipe to Petalinux to enable gnuradio. Please flesh out and improve!

* Change directory to `<proj_root>/project-spec/meta-mlayer`
* `git clone https://github.com/balister/meta-sdr.git`
* Change into the `meta-sdr` directory that was just created
* Select the right branch of the repository that matches the version of Yocto used by PetaLinux: `git checkout rocko`
* Run `petalinux-config`
* Select "Yocto settings -> User Layers ->"
* Add the setting `${proot}/project-spec/meta-sdr`
* Save and exit 
* Verify by viewing the file in `<proj_root>/build/conf/bblayers.conf`
* Add a line to `project-spec/meta-user/recipes-core/images/petalinux-image.bbappend` that says 
`IMAGE_INSTALL_append = " gnuradio"`
* Run petalinux-config -c rootfs 
* Select user packages -> gnuradio
* Run `petalinux-build`
* Once the build finishes, re-deploy the root file system, which now should contain a build of gnuradio.

For detailed instructions from Xilinx on how to customize the Petalinux rootfs, see 
[chapter 7 of UG1144](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_2/ug1144-petalinux-tools-reference-guide.pdf#G9.364401).
 