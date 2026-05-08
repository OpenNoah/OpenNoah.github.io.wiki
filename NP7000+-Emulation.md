NP7000+-specific steps.

# Create system image

Download `NP7000+(V3.3).*` from `NP7000【牛津版 8GB】TF卡修复升级程序V3.3.rar` from official website: \
<https://downloads.youxuepai.com/source/list.shtml#116&name=NP7000(%E7%89%9B%E6%B4%A5%E7%89%88)>

```shell
#!/bin/bash -ex
in="NP7000+(V3.3).idx"
# Create NP7000+ system image
./dump_mop_image.py -s $((8*1024*1024*1024)) "$in" .
# (Optional) Convert NAND image to qcow2 format
qemu-img convert -f raw -O qcow2 image.bin image.qcow2
```

# Others

The remaining steps are exactly the same as [NP7000 Emulation](NP7000-Emulation).

# Gallery

TODO
