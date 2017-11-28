## Source Code Type  
1. _**Own component**_  
  If this component can be reused in other project, we can create repository in **ETA/${component name}** for put source code. The recipe commit to **ETA/meta-blueplate-apps**.
1. _**Own "small program"**_  
  In development state, we may create some small programs, the source code can be committed to **ETA/blueplate-src/${small program name}** directly. The recipe commit to **ETA/meta-blueplate-apps**.
1. _**Open-Source component that we modify code.**_  
  if we modify open-source frequently, for this open source we can fork to FOSS/${opne-source name} and create a branch include our changes.   
  For this kind of component we need a .bbappend to replace the SRC_URI, the bbappend commit to **ETA/meta-blueplate-platform**

## ETA/blueplate-dev
```
blueplate-dev
├── getlayers.sh
└── README.md
```
### The tasks for getlayer.sh
1. clone **openbmc** from **ETA/openbmc**  
1. clone openbmc/meta-openbmc-machines/**meta-blueplate-platform** from **ETA/meta-blueplate-platform**  
1. clone openbmc/**blueplate-src**  from **ETA/blueplate-src**
1. clone openbmc/**blueplate-src/${Own component}**  from **ETA/${Own component}**
1. clone openbmc/**blueplate-src/${Open-Source}**  from **FOSS/${Open-Source}**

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