# 搭子地图 Android 外壳（TWA）

这个分支只放安卓 App 的外壳工程：App 打开 https://dazimap.com/ ，网站本身在 main 分支。
每次推送这个分支，GitHub Actions 会编出未签名的 APK 和 AAB，放进 out/。签名用上传密钥离线完成，密钥不在这个仓库里。
