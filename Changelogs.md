#### 20190323
_ROM Changes:_
* Hotspot/Tethering fixed
* Removed ipacm from device tree & instead using ipacm bundled with rom source
* CarrierConfig changes
* Swap changes

_Kernel Changes:_
* Low audio output in external speaker completely fixed
* Enabled fast io pagetable subset support
* Disabled irq time accounting & moved to tick cpu accounting
* Disabled hmp scheduler support since redmi 5 doesn't have heterogenous multi-processor and so don't need big.LITTLE cpu support
* Add BFQ i/o scheduler and made it as default i/o scheduler
* ROW i/o scheduler support removed

#### 20190317
_ROM Changes:_
* OSS camera hal upstreamed to LA.UM.7.6.r1-04300-89xx.0
* Ipacm hal upstreamed to LA.UM.7.6.r1-04300-89xx.0
* Defined TCP buffer sizes for various networks in qcom init file
* WFD blobs updated from tissot

_Kernel Changes:_
* Upstreamed to CAF tag LA.UM.7.6.r1-04300-89xx.0
* Audio driver cleaned up
* Video driver changes [Touch screen feels more responsive/smooth]
* Enable fast io pagetable subset support
* Enabled host based touch processing support [Unsure if it really changes anything since I have no idea if our touchscreen supports it?]
* Kcal support
* Westwood TCP congestion algorithm made as default [Makes network performance smooth/better]

#### 20190303
_ROM Changes:_
* RIL stack blobs reverted back to rosy oreo global beta
* RIL configs reverted back to to oreo based configs
* FM Radio update to Qti FM stack & FM2 app
* SDM graphics blobs updated to CAF LA.UM.7.5.r1-03700-8x96.0
* aptX blobs added to build [unsure if it works since I have no compatible device to test]
* Added some additional performance based system properties
* Removed unused audio configs [low audio shouldn't be an issue anymore]

_Kernel Changes:_
* Kernel built again from scratch using CAF source LA.UM.7.6.r1-04100-89xx.0 [Kernel version is 3.18.120]
* ZRAM's default algorithm changed to LZ4 (instead of LZO) since LZ4 is comparatively fast
* Decreased vibrator voltage to improve battery life [and also it doesn't feel like an earthquake is happening when the phone vibrates]
* ROW I/O is default scheduler
* sdFAT filesystem support

#### 20190215
_ROM Changes:_
* Updated SDM blobs to pie from nokia 6
* Some IMS blobs updated to pie from daisy_sprout
* Updated all oreo blobs to latest rosy oreo global beta [HM5Global_V10.1.3.0.ODAMIFI]
* Added health hidl hal, yet again *facepalm*
* Added call recording feature
* Fixed noise issue in audio recorded using call recording feature
* LTE network instability fixed
* Added dirac support - _can be enabled via, options -> Sound -> MI Sound Enhancer_

_Kernel Changes:_
* Upstreamed to 3.18.134

#### 20190203
* Phone in-call audio issues fixed (#####volte is broken again)
* Reverted radio blobs [radio, ims & qmi ] to rosy oreo global beta, since call timer doesn't work for outgoing voice calls with the pie blobs from daisy_sprout
* Updated all oreo blobs to latest rosy oreo global beta [miui_HM5Global_9.1.24]
* Reverted radio carrier config to oreo based configs
* Updated audio [except adsp], bluetooth & post processing blobs to daisy_sprout
* Reverted cluster based power profile. Now using non-cluster based power profile config
* Removed health hidl hal
* Enabled camera 2 api
* Enabled camera 3 api property, theoretically google camera should work but I tried couple cameras and both crashed

#### 20190128
_ROM Changes:_
* Added missing vndk libs
* Updated power profile to cluster based config
* Added configs to enable call recording feature
* Added a script to set correct baseband version

_Kernel Changes:_
* Upstreamed to 3.18.133
* ZRAM compression changed to LZ4

#### 20190126
_ROM Changes:_
* Enabled quota support
* Volte fixed
* Battery stats fixed
* Overlay configs changed to reflect pie settings
* All services are vendor based services now
* Added health hidl hal
* All msm8953 common blobs are updated from daisy pie [except audio, bluetooth & graphics blobs which are still from rosy miui global beta]

_Kernel Changes:_
* Enabled Swap & ZRAM
* Enabled LZ4 crypto support
* Added NTFS filesystem support
* Kernel name changed to doge

#### 20190122
* Hotspot fixed
* All audio blobs are now from miui oreo global beta
* Perf blobs updated from daisy pie

#### 20190115
* First ever Pie build using these trees
* Built with oreo sources from miui global beta
