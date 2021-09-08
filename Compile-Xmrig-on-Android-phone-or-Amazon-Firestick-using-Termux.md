# Compile on Android using Termux

1. First Download Termux onto your Android device you can find it on F-Droid as the Playstore version is no longer maintained.

2. Either type the command below directly into the Termux terminal on the device or SSH into it. 

3. Download the config file into the same directory rename it and modify your algo and pool details

***
PASTE THE FOLLOWING INTO THE TERMINAL:

1. `apt update && apt upgrade &&
apt install -y git wget proot build-essential cmake libmicrohttpd &&
git clone https://github.com/RabbitGray/Custom-xmrig --depth 1 &&
mkdir xmrig/build &&
cd xmrig/build &&
cmake -DWITH_HWLOC=OFF .. &&
make -j10`

2. `wget https://github.com/RabbitGray/Custom-xmrig/blob/master/example_android_config.conf`

3. `mv example_android_config.conf config.json`

4. `nano config.json` 
<img src="https://github.com/RabbitGray/Custom-xmrig/blob/e50bd264d969a88ce550dc1be4b531339d9544a8/doc/Screenshot_modify_settings.jpg" width="400" height="900">

***

5. `./xmrig --config config.json`
<img src="https://github.com/RabbitGray/Custom-xmrig/blob/e50bd264d969a88ce550dc1be4b531339d9544a8/doc/Screenshot_android_mining.jpg" width="400" height="900">

