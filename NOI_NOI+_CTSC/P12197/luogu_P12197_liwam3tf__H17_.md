## 题目分析

要卡自然溢出哈希。

考虑 $base$ 是偶数：当长度超过 $64$ 就可以让 $base^l\equiv 0\pmod{2^{64}}$。

考虑 $base$ 是奇数，使用 Thue Morse 序列，具体情况如下。

Thue Morse 序列是这样的，考虑有一个 $\texttt{01(ab)}$ 串。

定义 $¬(x)$ 表示对 $x$ 进行按位取反的串。

$s_0=\texttt{0}$，$s_i=s_{i-1}+¬(s_{i-1})$。

考虑做差 $\begin{aligned}
s_i-¬(s_i)&=(s_{i-1}\times base^{(2^{i-2})}+¬(s_{i-1}))+(¬(s_{i-1})\times base^{(2^{i-2})}+s_{i-1})\\
&=(s_{i-1}-¬(s_{i-1}))\times(base^{(2^{i-2})}-1)
\end{aligned}$。

进行换元：$f_i=s_i-¬(s_i),g_i=base^{(2^{i-2})}-1$。

即 $f_i=f_{i-1}\times g_i$，进而可推出 $f_i=f_1\times(\Pi_{j=2}^{i}g_j)$。

不难发现 $g$ 一定是偶数，但是这样太长了。

考虑优化 $g_i=base^{(2^{i-2})}-1=(base^{(2^{i-3})}-1)\times (base^{(2^{i-3})}+1)$，即 $g_i=g_{i-1}\times (base^{(2^{i-3})}+1)$。注意到后者也是偶数，经过推算，$i=12$ 即可。

部分内容参考 [OI Wiki](https://oiwiki.33dai.wiki/string/hash/#b-%E4%B8%BA%E5%A5%87%E6%95%B0)。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n=100000;
string s="",t;
int main(){
    s+=(char)(0);
    for(int i=1;i<=14;i++){
        t="";
        for(int i=0;i<s.size();i++)
            t+=(char)(s[i]^1);
        s=s+t;
    }
    s=s+(char)(1);
    for(int i=1;i<=64;i++)
        s=s+(char)(0);
    s=s+(char)(1);
    for(auto&c:s)
        if(c)
            c='b';
        else
            c='a';
    cout<<s.size()<<' '<<s.size()/2<<'\n'<<s;
    return 0;
}
```
