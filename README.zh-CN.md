# tqdm 的彩色中文进度条

给九个“中”字加上红色和复位控制码后，Python 数出 18 个字符，终端也恰好显示 18 列。旧版据此直接取前四个字符，结果只留下了半截颜色指令 `\x1b[31`。

在仓库根目录运行下面的代码，可以同时检查裁切函数和进度条输出。

```python
from tqdm import tqdm
from tqdm.utils import disp_len, disp_trim

text = "\x1b[31m" + "中" * 9 + "\x1b[0m"
assert len(text) == disp_len(text) == 18
print(repr(disp_trim(text, 4)))
print(repr(tqdm.format_meter(1, 2, 1, ncols=4, prefix=text, bar_format="{desc}")))
```

修复后，两行都输出 `'\x1b[31m中中\x1b[0m'`。两个红色汉字正好占四列，后续文字恢复默认颜色。如果只剩三列，就只保留一个汉字。

`disp_trim` 从左到右扫描，整段跳过已识别的 ANSI 控制码，遇到放不下的字符就停下。长描述无需再反复计宽。识别范围仍以 [`RE_ANSI`](tqdm/utils.py) 为准，宽字符仍按东亚宽度类别 F 和 W 计两列。此改动不处理 OSC 8 超链接，也没有调整组合字符的宽度。

本次修改基于 [tqdm/tqdm 的 58cfdc6](https://github.com/tqdm/tqdm/commit/58cfdc637a73d96aa9b0869438727e6eb1e47585)。原作者 Noam Yorav-Raphael、主要维护者 Casper da Costa-Luis 和其他贡献者的署名及许可见[项目首页](README.rst)和 [LICENCE](LICENCE)（MPL-2.0 AND MIT）。
