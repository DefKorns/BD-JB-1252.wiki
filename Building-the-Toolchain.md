# Building the Toolchain

## 1. Install and Configure BDJ-SDK

``` console
cd ~/
sudo apt-get install build-essential libbsd-dev git pkg-config openjdk-8-jdk-headless openjdk-11-jdk-headless
git clone --recurse-submodules https://github.com/john-tornblom/bdj-sdk
```

### Link Java Versions

``` console
ln -s /usr/lib/jvm/java-8-openjdk-amd64 bdj-sdk/host/jdk8
ln -s /usr/lib/jvm/java-11-openjdk-amd64 bdj-sdk/host/jdk11
```

### Build Host Tools

``` console
make -C bdj-sdk/host/src/makefs_termux
make -C bdj-sdk/host/src/makefs_termux install DESTDIR=$PWD/bdj-sdk/host
make -C bdj-sdk/target
```

------------------------------------------------------------------------

## 2. Install ps4-payload-sdk

### Dependencies

``` console
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install bash clang-18 lld-18
sudo apt-get install socat cmake meson pkg-config unzip
```

### Download SDK

``` console
wget https://github.com/ps4-payload-dev/sdk/releases/latest/download/ps4-payload-sdk.zip
sudo unzip -d /opt ps4-payload-sdk.zip
```

### Optional: Build from Source

``` console
export PS4_PAYLOAD_SDK=/opt/ps4-payload-sdk
git clone https://github.com/ps4-payload-dev/sdk.git
cd sdk
make DESTDIR=/opt/ps4-payload-sdk install
```

------------------------------------------------------------------------

## 3. Clone the Main Project

``` console
git clone -b poops --single-branch https://github.com/DefKorns/BD-JB-1252.git

export BDJSDK_HOME="/your/path/to/bdj-sdk"
export JAVA8_HOME="/usr/lib/jvm/java-8-openjdk-amd64"

echo "Your BDJSDK directory is: '$BDJSDK_HOME'"
echo "Your JAVA8 directory is: '$JAVA8_HOME'"
```

------------------------------------------------------------------------

## 4. Obtain bdjstack.jar and rt.jar

Copy from:

`/system_ex/app/NPXS20113`

To:

`bdj-sdk/target/lib/`
