# P12197 题解
看这东东升紫了我就写篇题解。
## 思路
数学。

容易证明如果 $b\equiv 0\pmod 2$ 时可以通过长字符串卡掉。

否则通过 Thue Morse 序列可以卡掉。

什么是 Thue Morse 序列呢？我们可以这样定义：
- $s_1=\texttt a$
- $s_n=s_{n-1}+!s_{n-1}$
- $!t$ 为把 $t$ 内所有 $\texttt a$ 换成 $\texttt b$，把 $\texttt b$ 换成 $\texttt a$。
:::info[为什么这样能卡]
证明参考 OI wiki。

设 $h_i$ 为 $s_i$ 的哈希值，$g_i$ 为 $!s_i$ 的哈希值：
$$h_i=h_{i-1}·b^{2^{i-2}}+g_{i-1}$$
$$g_i=g_{i-1}·b^{2^{i-2}}+h_{i-1}$$

相减可得：
$$h_i-g_i=(h_{i-1}-g_{i-1})(b^{2^{i-2}}-1)$$

我们发现两边出现了类似递推式的东西，所以我们可以设：
$$A_i=h_i-g_i$$  
$$B_i=b^{2^{i-2}}-1$$

---
$$A_i=A_{i-1}·B_i$$ 
$$A_i=A_1·B_1B_2\dots B_{i-1}$$

由于 $b^{2^{i-2}}$ 为奇数，所以 $B_i$ 为偶数。

容易得到：
$$2^{i-1}|A_i$$

但是我们无法输出长度为 $2^{64}$ 的字符串。

但是我们学过数学，可以化简：
$$B_i=B_{i-1}(b^{2^{i-3}}+1)$$  

设 $B_i=B_{i-1}·c$，所以 $2^i|B_{i}$。

而我们看看前面的式子，看到了：
$$A_i=A_1·B_1B_2\dots B_{i-1}$$

设 $B_i=2^i·r_i$，那么：
$$A_i=A_1·2^{\frac{i(i+1)}{2}}·r_1r_2 \dots r_{i-1}$$
$$2^{\frac{i(i+1)}{2}}|A_i$$

那么我们现在就是要解这么个不等式：
$$\frac{i(i+1)}{2}\ge 64$$  
$$i\ge11$$

$i$ 最小为 $11$，输出 $s_{11+1}=s_{12}$ 然后设 $l=2^{11}$ 就行了。
:::
输出 Thue Morse 序列有一个小技巧：  
（以下设 $s_{12}=S$）

$$S_i=\text{count}(i)$$

其中 $\text{count}(i)$ 为 $i$ 的二进制表示中 $1$ 的个数。  
但是输出时需要这么输出：
```cpp
cout << char('a' + (__builtin_popcount(i) % 2));
```

其证明难度较简单，故不在此证明。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
int main() {
	int n = (1 << 12);
	cout << n << ' ' << n / 2 << '\n';
	for (int i = 0; i < n; i++) {
		cout << char('a' + (__builtin_popcount(i) % 2));
	}
	return 0;
}
```

另外对于 $b\equiv 0\pmod 2$ 这个也可以卡。

ヾ(•ω•`)o
