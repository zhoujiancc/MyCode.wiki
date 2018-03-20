
git config --global http.proxy http://127.0.0.1:44784

git config --global https.proxy https://127.0.0.1:44784

export http_proxy=127.0.0.1:44784

export https_proxy=127.0.0.1:44784

export PATH="$PATH:/home/work/work/zhoujian/chromium/depot_tools"

export NO_AUTH_BOTO_CONFIG="$NO_AUTH_BOTO_CONFIG:/home/work/work/zhoujian/chromium/.boto"

###################################################################

mkdir ~/chromium && cd ~/chromium

fetch --nohooks chromium

###################################################################

cd src

./build/install-build-deps.sh

gclient sync   gclient sync --no-history --shallow  -j4

gclient runhooks


Build:

gn gen out/Default

ninja -C out/Default chrome


