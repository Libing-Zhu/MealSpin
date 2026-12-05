# MealSpin

西浦太仓美食地图与转盘。支持中英文切换、餐饮筛选、订单截图识别和区域转盘。

## 打开网页

在 GitHub 下载 [MealSpin.html](MealSpin.html)，然后用浏览器打开本地文件。订单截图在浏览器本地处理。高德导航和外卖平台链接需要联网。

## 从源码构建

解压 [MealSpin-source.zip](MealSpin-source.zip)，在解压目录运行：

```sh
python3 work/mealspin-v2/build.py
node work/mealspin-v2/check.cjs
```

构建产物位于 `outputs/MealSpin_V2/MealSpin.html`。
