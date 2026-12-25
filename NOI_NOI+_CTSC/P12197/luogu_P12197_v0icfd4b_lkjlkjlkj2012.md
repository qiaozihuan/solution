### 思路

首先这题是自然溢出，所以不能使用生日悖论冲过去了。

设定义于 $01$ 串的函数 $h(s)=\sum_{i=0}^{|s|-1}s_ibase^{|s|-i-1}$。

考虑加强版的题意：找到长度相等的 $01$ 串 $s,t$（$0$ 索引），使得 $h(s)\equiv h(t)\pmod2^{64}$。最后把 $s,t$ 中的 $0$ 替换成 $\text{a}$，$1$ 替换成 $\text{b}$，拼接，取 $l=|s|=|t|$，$n=|s|+|t|$ 即可。

对于 $base$ 为偶数情况，一个 $s=0\underbrace{00\dots0}_{64}$，$t=1\underbrace{00\dots0}_{64}$ 可以直接卡掉。但奇数情况怎么做呢？

由于 $2^{64}$ 模数不怎么好做，考虑低阶情况。

设 $01$ 串 $s$ 将 $0$ 替换成 $1$，$1$ 替换成 $0$ 的结果为 $\overline{s}$。

我们显然容易找到 $2^1$ 模数的反例：$s_1=01$，$\overline{s_1}=10$。我们考虑如何扩展。

则根据~~对称性~~玄学，考虑 $s_2=s_1+\overline{s_1}=0110$，$\overline{s_2}=1001$，可以发现这是 $2^4$ 模数的反例，这是一个巨大的进展！

我们迭代这种操作，设 $s_{n+1}=s_n+\overline{s_n}$（$n\ge1$），则 $h(s_{n+1})=base^{2^n}h(s_n)+h(\overline{s_n})$。但这根本无法化简，别急，同理 $h(\overline{s_{n+1}})=base^{2^n}h(\overline{s_n})+h(s_n)$，则 $h(s_{n+1})-h(\overline{s_{n+1}})=(base^{2^n}-1)(h(s_n)-h(\overline{s_n}))$，这又是一个递推式！

根据平方差公式，$base^{2^n}-1=(base^{2^0}+1)(base^{2^0}-1)(base^{2^1}-1)(base^{2^2}-1)\dots(base^{2^{n-1}}-1)$，因此其至少被 $2^n$ 整除。所以 $2^{\frac{n(n+1)}{2}}|h(n)$，$n\ge11$ 时 $s_n$，$\overline{s_n}$ 即可卡掉。实际上由于这只是一个下限，$n$ 取 $10$ 也可以通过。

当然，由于 $s_n+\overline{s_n}=s_{n-1}+\overline{s_{n-1}}+\overline{s_{n-1}}+s_{n-1}$，可以顺便卡掉偶数 $base$。

这其实就是 Thue Morse 序列。实现时可以用 $\operatorname{popcount}(i)\bmod2$ 计算（$0$ 索引）。

### 代码

:::warning[真的要查看代码吗？]
```cpp
#include <bits/stdc++.h>
using namespace std;
int main()
{
 	ios::sync_with_stdio(0),cin.tie(0);
    int n=4096,l=2048;
    cout<<n<<" "<<l<<endl;
    for(int i=0;i<n;i++)
        cout<<(char)('a'+(__builtin_popcount(i)&1));
 	return 0;
}
```
:::
