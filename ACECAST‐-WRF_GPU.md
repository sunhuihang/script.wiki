1.acecast 官网 及 下载链接

https://acecast-docs.readthedocs.io/en/latest/Releases.html

2. 安装手册链接

https://acecast-docs.readthedocs.io/en/latest/InstallationGuide.html#installationguide


先下载并安装nvhpc ，按照对应版本，我的cuda版本是12.2，nvhpc提供有11.8和12.3的，我下载12.3的nvhpc

export NVHPC_INSTALL_DIR=$HOME/nvhpc     # feel free to change this path 改这个路径到指定安装目录，会自动创建这个目录

export NVHPC_INSTALL_TYPE=single

export NVHPC_SILENT=true

wget https://developer.download.nvidia.com/hpc-sdk/24.3/nvhpc_2024_243_Linux_x86_64_cuda_multi.tar.gz

tar xpzf nvhpc_2024_243_Linux_x86_64_cuda_multi.tar.gz

nvhpc_2024_243_Linux_x86_64_cuda_multi/install   #进入到目录里 ./install

 
echo '#!/bin/bash'"
export NVARCH=\`uname -s\`_\`uname -m\`
export NVCOMPILERS=$NVHPC_INSTALL_DIR
export MANPATH=\$MANPATH:\$NVCOMPILERS/\$NVARCH/24.3/compilers/man
export PATH=\$NVCOMPILERS/\$NVARCH/24.3/compilers/bin:\$PATH
export LD_LIBRARY_PATH=\$NVCOMPILERS/\$NVARCH/24.3/compilers/lib:\$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=\$NVCOMPILERS/\$NVARCH/24.3/cuda/12.3/lib64:\$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=\$NVCOMPILERS/\$NVARCH/24.3/math_libs/12.3/lib64:\$LD_LIBRARY_PATH

export PATH=\$NVCOMPILERS/\$NVARCH/24.3/comm_libs/openmpi/openmpi-3.1.5/bin:\$PATH
export LD_LIBRARY_PATH=\$NVCOMPILERS/\$NVARCH/24.3/comm_libs/openmpi/openmpi-3.1.5/lib:\$LD_LIBRARY_PATH
export MANPATH=\$MANPATH:\$NVCOMPILERS/\$NVARCH/24.3/comm_libs/openmpi/openmpi-3.1.5/man
" > $NVHPC_INSTALL_DIR/acecast_env.sh   #这个生成的就是用的环境变量文件，也可以放到 home下面，跟其他环境变量放一块方便用

安装完nvhpc后再下载acecast 目前最新版本是v4.0.2对应wrfv4.6.0 ，免编译安装，直接解压有依赖环境就能用

wget https://tqi-public.s3.us-east-2.amazonaws.com/distros/acecast-v4.0.2%2Blinux.x86_64.haswell.nvhpc24.3.tar.gz

tar -xf acecast-v4.0.2+linux.x86_64.haswell.nvhpc24.3.tar.gz

进入到/home/qixiang/sunhh/LIBRARIES/acecast-v4.0.2/acecast 其中run下面就是运行wrf的必要文件

####################### 注意 把**名为ex.acecast-trial.lic的许可文件放到这个run里面**，如果过期了，就要替换否则无法运行,这个是去他们网站申请的，会发到邮箱

https://acecast-docs.readthedocs.io/en/latest/InstallationGuide.html#acquirealicense (现在注册都要先花10美元)

然后写入环境变量export RLM_LICENSE=$acecast_dir/run/acecast-trial.lic

没有许可文件或者过期，运行显示

<img width="757" height="463" alt="image" src="https://github.com/user-attachments/assets/5ef2d5ad-0a6d-4764-a1dd-1ad6ba0dbfcd" />

查看rsl.error.0000显示

<img width="451" height="293" alt="image" src="https://github.com/user-attachments/assets/e1f314f5-6f20-4773-b005-99769688054e" />

####################### 

创建一个个例进行测试

mkdir test 

cd test

ln -sf ../run/* .

ln -s $sample_wps/met_em.*nc .  #把样例的met*nc文件链接过来

cp $sample_real/namelist.input . 

./acecast-advisor.sh --tool support-check  #运行来检查 namelist中的参数化方案是否都支持

有不支持的选项会显示
<img width="1133" height="807" alt="image" src="https://github.com/user-attachments/assets/97e1b8d4-0a38-4ce4-853a-496f14355cdb" />


把namelist里的不支持的参数化都改成里面有的，然后再运行检查一遍就ok了

<img width="1118" height="476" alt="image" src="https://github.com/user-attachments/assets/fe83b516-fdeb-48bc-af59-bb42ffc93264" />

mpirun -np 32 ./real.exe #32可以改成合适的并行核心数，可以直接用他的real.exe，会有错误信息，但是只要wrfbdy和wrfinput正常产生就对了

<img width="782" height="788" alt="image" src="https://github.com/user-attachments/assets/7029674c-7264-4e60-98c9-937c9167399d" />

<img width="838" height="710" alt="image" src="https://github.com/user-attachments/assets/ce89daf5-dc5a-4455-b78d-8f564973c65f" />

或者用tail -n 5 rsl.error.0000 看看有没有 SUCCESS

<img width="676" height="105" alt="image" src="https://github.com/user-attachments/assets/52936587-d3ac-42af-aefd-eb5b72ced3da" />

用mpirun [MPIRUN_OPTIONS] gpu-launch.sh [--gpu-list GPU_LIST] acecast.exe 来指定运行gpu版的wrf

mpirun -n 4 ./gpu-launch.sh ./acecast.exe