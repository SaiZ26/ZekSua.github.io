---
title: 如何创建自己的pytho包
date: 2024-12-27 00:00:00
categories:
  - 个人分享
sticky: true
tags: []
---

当我们在使用python进行数据分析后，很多时候都会自己写一些特定的函数和类等，但这些函数经常在不同的地方使用
为了方便使用，我们可以将这些函数封装成一个python包，这样我们就可以在不同的项目中使用这些函数了🤓🤓🤓

### 第一步：创建根目录及子目录–>yourtools/db

```bash
$ mkdir yourtools
example packages
    ├── yourtools              根目录
    │   └── db                 子目录（一些功能函数、类）
    │       ├── __init__.py  初始文件（每一个子目录下都需要一个）
    │       └── your_wrok.py     工具类
    ├── requirements.txt     依赖库
    ├── setup.py             安装脚本
    ├── README.md          说明文档
    ├── upload_pypi.sh       上传到官方PyPI仓库脚本
    ├── upload_pypi_test.sh 上传到官方测试PyPI仓库脚本
```

<!-- more -->

其中yourtools为根目录，db为子目录（一些功能函数、类），还可以添加liecense.txt文件。
setup.py文件:wrench:比较关键，一般在该文件内约定此次分发的包的版本号、名称、作者、联系方式、项目地址、python版本要求等信息

```python
import setuptools #导入setuptools打包工具

with open("README.md", "r", encoding="utf-8") as fh:
    long_description = fh.read()

setuptools.setup(
    name="example-pkg-YOUR-USERNAME", # 用自己的名替换其中的YOUR_USERNAME_
    version="0.0.1",    #包版本号，便于维护版本
    author="Example Author",    #作者，可以写自己的姓名
    author_email="author@example.com",    #作者联系方式，可写自己的邮箱地址
    description="A small example package",#包的简述
    long_description=long_description,    #包的详细介绍，一般在README.md文件内
    long_description_content_type="text/markdown",
    url="https://github.com/pypa/sampleproject",    #自己项目地址，比如github的项目地址
    packages=setuptools.find_packages(),
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
    ],
    python_requires='>=3.6',    #对python的最低版本要求
)
```

### 第二步：将需要集合的功能函数和类封装到your_wrok.py中

your_work.py中包含功能函数或类MySQL等，可以编写__init__.py，方便后续直接导入特定功能函数或类

```python
# __init__.py
from .db.your_work import MySQL
```

### 第三步：可以编写readme帮助文档，方便后续使用

### 第四步：本地的下载与使用

在虚拟环境中进入根目录（anaconda的环境下），直接pip install . 就可，然后需将根目录yourtools整个复制到 d:\anaconda\envs\molclr\lib\site-packages中，随后就可以使用

### 第五步：本地打包

#### 安装更新python自带的setuptools和wheel

```python
#安装或更新setuotools和wheel
python3 -m pip install  --upgrade setuptools wheel
```

#### 在终端进入到example packages目录下

```bash
$ cd example packages
$ python3 setup.py sdist bdist_wheel
```

运行完毕后，如果顺利，则会在与setup.py文件同一层级，产生一个dist文件夹，该文件夹内会包含whl和tar.gz类型文件。

### 第六步：上传到官方PyPi上

再上传到官方之前，可使用twine进行测试

安装twine，再使用twine测试上传

```bash
$ python3 -m pip install --user --upgrade twine
$ python3 -m twine upload --repository testpypi dist/*
```

当运行以上命令后，一般会出现Enter your username和Enter your password提示，其中username输入__token__，password输入token值（使用测试环境的token值），然后按Enter即可。之后直接上传即可

```bash
$ python3 -m twine upload dist/*
```

当运行以上命令后，一般会出现Enter your username和Enter your password提示，其中username输入__token__，password输入token值（使用正式环境的token值），然后按Enter即可。

### 第七步：使用pip进行测试和安装

```bash
$ pip install example-pkg-YOUR-USERNAME
```

后续对包进行更新后，修改setup.py中的版本信息等

### 第八步：如何部署到github上

等我将自己的包正式部署到github上后再进行分析👯‍♂️👯‍♂️👯‍♂️
