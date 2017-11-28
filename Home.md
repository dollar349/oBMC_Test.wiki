## Source Code Type  
1. Own component  
1. Own "small program"
1. Open-Source component that we modify code. 

## ETA/blueplate-dev
```
blueplate-dev
├── getlayers.sh
└── README.md
```
After executing getlayer.sh  
```
blueplate-dev
├── getlayers.sh
├── openbmc
│   ├── bitbake -> import-layers/yocto-poky/bitbake
│   ├── blueplate-src  <=== [ETA/blueplate-src]
│   │   ├── LM75-PropertiesChanged-example  <=== [Own "small program"]
│   │   ├── phosphor-ipmi-host  <=== [for example,  Open-Source component that we modify code]
│   │   └── vertiv-xxxx  <=== [Own component]
│   ├── build
│   ├── customrc
│   ├── documentation -> import-layers/yocto-poky/documentation
│   ├── import-layers
│   ├── LICENSE -> import-layers/yocto-poky/LICENSE
│   ├── meta -> import-layers/yocto-poky/meta
│   ├── meta-openbmc-bsp
│   ├── meta-openbmc-machines
│   │   ├── meta-blueplate-platform  <=== [ETA/meta-blueplate-platform]
│   │   ├── meta-evb
│   │   ├── meta-openpower
│   │   └── meta-x86
│   ├── meta-phosphor
│   ├── meta-poky -> import-layers/yocto-poky/meta-poky
│   ├── meta-selftest -> import-layers/yocto-poky/meta-selftest
│   ├── meta-skeleton -> import-layers/yocto-poky/meta-skeleton
│   ├── meta-yocto-bsp -> import-layers/yocto-poky/meta-yocto-bsp
│   ├── oe-init-build-env -> import-layers/yocto-poky/oe-init-build-env
│   ├── oe-init-build-env-memres -> import-layers/yocto-poky/oe-init-build-env-memres
│   ├── openbmc-env
│   ├── README.md
│   └── scripts -> import-layers/yocto-poky/scripts
└── README.md
```