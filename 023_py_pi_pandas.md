# ラズパイでpandasがインポートできない

```
(env_twilite) pi@raspberrypi11:~/study_twilite $ python study_csv.py 
Traceback (most recent call last):
  File "study_csv.py", line 1, in <module>
    import pandas as pd
  File "/home/pi/study_twilite/env_twilite/lib/python3.7/site-packages/pandas/__init__.py", line 17, in <module>
    "Unable to import required dependencies:\n" + "\n".join(missing_dependencies)
ImportError: Unable to import required dependencies:
numpy: 

IMPORTANT: PLEASE READ THIS FOR ADVICE ON HOW TO SOLVE THIS ISSUE!

Importing the numpy C-extensions failed. This error can happen for
many reasons, often due to issues with your setup or how NumPy was
installed.

We have compiled some common reasons and troubleshooting tips at:

    https://numpy.org/devdocs/user/troubleshooting-importerror.html

Please note and check the following:

  * The Python version is: Python3.7 from "/home/pi/study_twilite/env_twilite/bin/python"
  * The NumPy version is: "1.19.4"

and make sure that they are the versions you expect.
Please carefully study the documentation linked above for further help.

Original error was: libf77blas.so.3: cannot open shared object file: No such file or directory
```

- 参考にした記事
  - https://qiita.com/Avocado/items/ba800e5afffc2bd98dc6
  - https://qiita.com/hideki0145/items/298725f476d9164626ce

- 解決した方法

```
  110  sudo apt-get install python-pandas
  111  python study_csv.py 
  112  pip install pandas
  113  python study_csv.py 
  114  sudo apt install libatlas-base-dev
  115  python study_csv.py 
```

