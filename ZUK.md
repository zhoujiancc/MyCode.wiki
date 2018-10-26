来自西班牙的lineageos 15.1 完整Treble支持
https://ota.zuk.qnsystem.com/download/z2_plus/

yc9559
https://github.com/yc9559/cpufreq-interactive-opt/blob/master/20180603-description.md
https://github.com/yc9559/cpufreq-interactive-opt/tree/master/project/20180603-2

https://liufw.cn/177.html

yc调度Magisk
https://github.com/cjybyjk/WIPE_flashable/blob/master/README.md

指纹
init.qcom.rc
 #fingerprint service
service gx_fpd /system/bin/gx_fpd
init.rc	↓
 #add for fingerprint
 #add for pfc
 #add for goodix
 
 service goodixfpd /system/bin/goodixfingerprinted
 service fingerprintd /system/bin/fingerprintd

ueventd.qcom.rc
 # Fingerprint device 
 
