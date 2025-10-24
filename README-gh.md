gh repo clone broerman/yopass
cd yopass
git checkout -b 3weeks
git apply 3weeks.patch
git apply validexp.patch
git add .
git commit -m "3 weeks option"
git fetch upstream
git rebase upstream/master
git push origin  3weeks
sudo systemctl start docker
TAG=$(date +%Y%m%d)
docker build -t gh/yopass:$TAG .


docker save -o gh-yopass-$TAG.tar gh/yopass:$TAG




git push origin  3weeks

git clone --branch 3weeks --single-branch https://github.com/broerman/yopass.git


