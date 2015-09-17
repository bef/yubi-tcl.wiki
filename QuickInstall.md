# QuickInstall #

The following few steps lead to a running validation server. However it is strongly recommended to read the elaborated version of this documentation.
  1. Install tcl >= 8.5 and tcllib; e.g. `apt-get install tcl8.5 tcllib`
  1. Extract or checkout the software to /opt/yubi-tcl.
  1. `mkdir /var/cache/yubi ; chown www-data:www-data /var/cache/yubi`
  1. Link verify-script to your cgi-bin directory; e.g. `ln -s /opt/yubi-tcl/cgi-verify-2.0.tcl /usr/lib/cgi-bin`
  1. Copy etc/yubiconfig.tcl.sample to etc/yubiconfig.tcl and edit to suit your installation
  1. (optional) Run a quick test: `/opt/yubi-tcl/test/yubilibtest.tcl`
  1. Copy data.sample to data and edit/add API users and yubikeys to /opt/yubi-tcl/data (see tools/yubi\_key\_mgmt.tcl)