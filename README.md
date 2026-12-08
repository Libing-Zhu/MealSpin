# MealSpin

西浦太仓美食地图与转盘。支持中英文切换、餐饮筛选、订单截图识别和区域转盘。

## 在线体验

[打开 MealSpin 网页](https://libing-zhu.github.io/MealSpin/MealSpin.html)即可使用转盘和美食地图，无需登录。订单截图在浏览器本地识别。

手机可直接扫下面的二维码打开网页。

[![扫码打开 MealSpin](MealSpin-QR.svg)](https://libing-zhu.github.io/MealSpin/MealSpin.html)

## 转盘推荐逻辑 Dashboard

[打开 MealSpin Dashboard](https://libing-zhu.github.io/MealSpin/MealSpin_Wheel_Dashboard.html)，可切换中英文并体验转盘推荐演示。

[![扫码打开 MealSpin Dashboard](MealSpin-Dashboard-QR.svg)](https://libing-zhu.github.io/MealSpin/MealSpin_Wheel_Dashboard.html)

## 下载

可下载 [MealSpin.html](MealSpin.html) 并用浏览器打开。高德导航和外卖平台链接需要联网。

## 从源码构建

解压 [MealSpin-source.zip](MealSpin-source.zip)，在解压目录运行以下命令。

```sh
python3 work/mealspin-v2/build.py
node work/mealspin-v2/check.cjs
```

构建产物位于 `outputs/MealSpin_V2/MealSpin.html`。

