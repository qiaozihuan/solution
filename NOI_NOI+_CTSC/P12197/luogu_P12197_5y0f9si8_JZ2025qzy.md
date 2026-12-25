# 题解：Hash Killer I
蒟蒻的第一篇题解，望管理员通过一下~~~

## 题意

简单来说，就是让我们构造 hack 数据，来卡掉自然溢出哈希。

## 分析
对于本题的哈希，有两种情况，于是我们就要分情况讨论。

### 情况一：$base$ 为偶数

当 $base\bmod2=0$ 时，

$hash(s)=s_1\cdot b^l+s_2\cdot b^{l-1}+\cdots+s_l\cdot b\pmod M$，其中，$M$ 为 $2^{64}$。

由此，我们可以发现：若 $l\ge64$，那么 $s_i\cdot b^l \equiv0\pmod M$。

所以，我们只要构造形如：

`aaa...a`

`baa...a`

且长度大于 $64$ 的字符串，就能卡掉自然溢出。

### 情况二：$base$ 为奇数

定义 $!s_i$ 为：把 $s_i$ 中所有字符反转。就是把 `a` 变成 `b`，把 `b` 变成 `a`。

再定义 $hash_i$ 为 $s_i$ 的 Hash 值，$!hash_i$ 为 $!s_i$ 的 Hash 值。

然后，不断构造 $s_i=s_{i-1}+s_{i-1}$。

最后，得到的 $s_{12}$ 和 $!s_{12}$ 就是我们要的两个字符串。

---
以上部分内容参考了 [OI-WiKi](https://oi-wiki.org/string/hash/) 的内容。

## AC代码
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
char str[10005];
int main() {
	cout << (1 << 11) + 'A' << " " << (1 << 10) << endl;
	int x = 1;
	str[1] = 'a';
	for (int i = 1; i < 12; ++i) {
		for (int j = 1; j <= x; ++j)
			str[x + j] = str[j] == 'a' ? 'b' : 'a';
		x <<= 1;
	}
	for (int i = 1; i <= x; ++i) {
		printf("%c", str[i]);
	}
	for (int i = 1; i < 66; ++i) {
		putchar('a');
	}
	return 0;
}
```
