## meta-openbmc-machines/meta-openpower layer
```
meta-openbmc-machines/meta-openpower (tree -L 2)
├── classes
│   ├── openpower-fru-vpd.bbclass
│   └── openpower-occ-control.bbclass
├── common
│   ├── recipes-bsp
│   └── recipes-phosphor (recipes for openpower?)
├── conf
│   ├── layer.conf
│   └── machine
├── COPYING.apache-2.0
├── COPYING.MIT
├── LICENSE
├── meta-ibm (company?)
│   ├── conf
│   ├── meta-firestone (MACHINE)
│   ├── meta-garrison   (MACHINE)
│   ├── meta-palmetto  (MACHINE)
│   ├── meta-romulus   (MACHINE)
│   └── meta-witherspoon  (MACHINE)
├── meta-ingrasys  (company?)
│   ├── conf
│   └── meta-zaius  (MACHINE)
└── meta-rackspace  (company?)
    ├── conf
    └── meta-barreleye  (MACHINE)

```

## meta-openpower/common/recipes-phosphor
```
meta-openpower/common/recipes-phosphor (tree -L 2)
├── dbus
│   ├── openpower-dbus-interfaces.bb
│   ├── openpower-dbus-interfaces-mapper-config-native.bb
│   └── phosphor-mapper-config-native%.bbappend
├── debug
│   ├── openpower-debug-collector
│   ├── openpower-debug-collector.bb
│   └── openpower-debug-collector.inc
├── flash
│   ├── openpower-software-manager
│   └── openpower-software-manager.bb
├── fsi
│   ├── op-fsi
│   └── op-fsi.bb
├── host
│   ├── checkstop-monitor
│   ├── checkstop-monitor.bb
│   ├── op-host-control
│   ├── op-proc-control.bb
│   ├── p9-cfam-override.bb
│   ├── p9-host-start.bb
│   └── p9-vcs-workaround.bb
├── inventory-upload
│   ├── inventory-upload
│   └── inventory-upload.bb
├── ipmi
│   ├── hostboot-inventory-config
│   ├── hostboot-inventory-config-native.bb
│   ├── openpower-ipmi-oem.bb
│   ├── openpower-ipmi-oem-error-native.bb
│   ├── openpower-ipmi-oem.inc
│   ├── openpower-ipmi-oem-sensor-inventory-mrw
│   ├── openpower-ipmi-oem-sensor-inventory-mrw-native.bb
│   ├── openpower-ipmi-oem-whitelist
│   ├── openpower-ipmi-oem-whitelist-native.bb
│   └── phosphor-logging-error-logs-native.bbappend
├── logging
│   └── phosphor-logging.bbappend
├── occ
│   ├── openpower-occ-control
│   ├── openpower-occ-control.bb
│   ├── openpower-occ-control-config-example-native.bb
│   ├── openpower-occ-control-config-mrw-native.bb
│   └── openpower-occ-control.inc
├── packagegroups
│   ├── nativesdk-packagegroup-sdk-host.bbappend
│   ├── packagegroup-obmc-apps.bbappend
│   ├── packagegroup-obmc-ipmid-providers.bbappend
│   ├── packagegroup-obmc-ipmi-sensors.bbappend
│   ├── packagegroup-obmc-phosphor-debugtools.bbappend
│   └── packagegroup-op-apps.bb
└── vpd
    ├── openpower-fru-inventory-example
    ├── openpower-fru-inventory-example-native.bb
    ├── openpower-fru-inventory-mrw-native.bb
    ├── openpower-fru-properties-example
    ├── openpower-fru-properties-example-native.bb
    ├── openpower-fru-properties-mrw
    ├── openpower-fru-properties-mrw-native.bb
    ├── openpower-fru-vpd
    ├── openpower-fru-vpd.bb
    ├── openpower-fru-vpd.inc
    ├── openpower-fru-vpd-layout
    └── openpower-fru-vpd-layout-native.bb
```

## meta-openpower/conf/machine
```
meta-openpower/conf/machine (tree)
└── include
    ├── openpower.inc
    ├── p8.inc
    └── p9.inc
```

## meta-openpower/meta-ibm/meta-palmetto
```
meta-openpower/meta-ibm/meta-palmetto (tree -L 3)
├── conf
│   ├── bblayers.conf.sample
│   ├── conf-notes.txt
│   ├── layer.conf
│   ├── local.conf.sample
│   └── machine
│       └── palmetto.conf
├── recipes-kernel
│   └── linux
│       ├── linux-obmc
│       └── linux-obmc_%.bbappend
├── recipes-phosphor
│   ├── ipmi
│   │   ├── palmetto-ipmi-inventory-map
│   │   ├── palmetto-ipmi-inventory-map-native.bb
│   │   ├── phosphor-ipmi-fru-properties%
│   │   ├── phosphor-ipmi-fru-properties%.bbappend
│   │   ├── phosphor-ipmi-sensor-inventory%
│   │   └── phosphor-ipmi-sensor-inventory%.bbappend
│   ├── leds
│   │   ├── palmetto-led-manager-config
│   │   └── palmetto-led-manager-config-native.bb
│   ├── mrw
│   │   ├── mrw-native
│   │   └── mrw-native.bbappend
│   ├── packagegroups
│   │   ├── packagegroup-obmc-apps.bbappend
│   │   └── packagegroup-op-apps.bbappend
│   ├── sensors
│   │   ├── phosphor-hwmon%
│   │   └── phosphor-hwmon%.bbappend
│   └── workbook
│       └── palmetto-config.bb
└── recipes.txt
```

## meta-openpower/meta-ibm/meta-witherspoon
```
meta-openpower/meta-ibm/meta-witherspoon  (tree -L 3)
├── conf
│   ├── bblayers.conf.sample
│   ├── conf-notes.txt
│   ├── layer.conf
│   ├── local.conf.sample
│   └── machine
│       └── witherspoon.conf
├── recipes-kernel
│   └── linux
│       ├── linux-obmc
│       └── linux-obmc_%.bbappend
├── recipes-phosphor
│   ├── chassis
│   │   ├── avsbus-control
│   │   ├── avsbus-control.bb
│   │   ├── obmc-mgr-inventory%
│   │   ├── obmc-mgr-inventory%.bbappend
│   │   ├── vcs-pre-post
│   │   ├── vcs-pre-post.bb
│   │   ├── vrm-control
│   │   └── vrm-control.bb
│   ├── console
│   │   ├── obmc-console
│   │   └── obmc-console.bbappend
│   ├── dbus
│   │   ├── phosphor-dbus-monitor.bbappend
│   │   └── phosphor-dbus-monitor-config-native%.bbappend
│   ├── fans
│   │   ├── phosphor-fan%
│   │   ├── phosphor-fan%.bbappend
│   │   ├── phosphor-fan-control-events-config-native
│   │   ├── phosphor-fan-control-events-config-native.bbappend
│   │   ├── phosphor-fan-control-fan-config%
│   │   ├── phosphor-fan-control-fan-config%.bbappend
│   │   ├── phosphor-fan-control-zone-conditions-config-native
│   │   ├── phosphor-fan-control-zone-conditions-config-native.bbappend
│   │   ├── phosphor-fan-control-zone-config-native
│   │   ├── phosphor-fan-control-zone-config-native.bbappend
│   │   ├── phosphor-fan-monitor-config-native
│   │   ├── phosphor-fan-monitor-config-native.bbappend
│   │   ├── phosphor-fan-presence-config-native%
│   │   ├── phosphor-fan-presence-config-native%.bbappend
│   │   ├── witherspoon-fan-policy
│   │   ├── witherspoon-fan-policy-native.bb
│   │   ├── witherspoon-fan-watchdog
│   │   ├── witherspoon-fan-watchdog.bb
│   │   ├── witherspoon-thermal-policy
│   │   └── witherspoon-thermal-policy-native.bb
│   ├── flash
│   │   └── phosphor-software-manager.bbappend
│   ├── gpio
│   │   ├── phosphor-gpio-monitor
│   │   └── phosphor-gpio-monitor.bbappend
│   ├── host
│   │   └── p9-host-start.bbappend
│   ├── images
│   │   └── obmc-phosphor-image.bbappend
│   ├── ipmi
│   │   ├── phosphor-ipmi-fru-read-bmc-inventory%
│   │   ├── phosphor-ipmi-fru-read-bmc-inventory%.bbappend
│   │   ├── phosphor-ipmi-host
│   │   └── phosphor-ipmi-host.bbappend
│   ├── mboxd
│   │   ├── mboxd
│   │   └── mboxd.bbappend
│   ├── packagegroups
│   │   ├── packagegroup-obmc-apps.bbappend
│   │   └── packagegroup-op-apps.bbappend
│   ├── power
│   │   ├── phosphor-logging-error-logs-native.bbappend
│   │   ├── witherspoon-pfault-analysis
│   │   ├── witherspoon-pfault-analysis.bb
│   │   ├── witherspoon-pfault-analysis-error-native.bb
│   │   ├── witherspoon-pfault-analysis.inc
│   │   ├── witherspoon-power-supply-policy
│   │   └── witherspoon-power-supply-policy-native.bb
│   ├── sensors
│   │   ├── phosphor-hwmon%
│   │   └── phosphor-hwmon%.bbappend
│   ├── settings
│   │   ├── phosphor-settings-read-settings-mrw
│   │   └── phosphor-settings-read-settings-mrw.bbappend
│   ├── systemd
│   │   ├── systemd
│   │   └── systemd_%.bbappend
│   ├── vpd
│   │   └── openpower-fru-vpd.bbappend
│   └── workbook
│       ├── devtree-config
│       ├── devtree-config-native.bb
│       └── witherspoon-config.bb
└── recipes.txt

```

ref: https://kknews.cc/zh-tw/digital/4geemx.html
