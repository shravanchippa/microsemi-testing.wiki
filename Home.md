Welcome to the microsemi-testing wiki!

dtc -I dts riscvpc.dts -O dtb -o riscvpc.dtb

git clone https://github.com/Microsemi-SoC-IP/mpfs-riscv-pk.git
cd mpfs-riscv-pk
git checkout mpfs

mkdir output

cd output

../configure --host=riscv64-unknown-linux-gnu --with-payload=./vmlinux-stripped --enable-logo

make

riscv64-unknown-linux-objcopy -S -O binary --change-addresses -0x80000000 bbl bbl.bin

wget  https://raw.githubusercontent.com/praveenvattipalli/RISCV-board/lc_mpfs_dev_kit_yocto/meta-riscv/recipes-devtools/riscv-tools/files/0001-add-acinclude.m4.patch
