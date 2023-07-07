参照WRFDA历史添加同化接口的Commit记录https://github.com/wrf-model/WRF/commit/637ecb73469b32a88c96c8c8ddaf6ac7c855ab50 \
修改或添加以下共15个文件\
![image](https://github.com/sunhuihang/script/assets/56792866/5fae5d3f-5de4-4d31-a45e-a05cc9d4790b) \
其中修改module_radiance.f90时，不管能否使用crtm，都必须把crtm名称部分补上，这是namelist.input读取通过仪器代码对应仪器的关键\
![image](https://github.com/sunhuihang/script/assets/56792866/9e239c2c-16bd-48bb-8cd8-204535140808)\
添加radiance_info下的仪器通道信息文件时，注意RTTOV一般都是从1开始（例如AGRI 8-14 在RTTOV中为1-7），通道要写成1开始的\
VARBC.in的通道号也要与radiance_info中保持一致\
15个文件修改完毕后，需要将var/da/da_radiance/下的 da_read_obs_*.inc 和 da_qc_*.inc文件链接到var/build下