### 题意

一个数字的数字根定义为：将这个数字变成这个数字每一位数字之和，重复直到小于 $10$，得到的数字。
给定序列 $a_i$，区间 $[l,r]$ 的数字根定义为 $\sum_{i=l}^r a_i$ 的数字根。$q$ 组询问，需要求出求出区间 $[l,r]$ 所有子区间最大的前 $5$ 个不同的数字根。

### 思路

求数字根是一个迭代的过程，不好处理。考虑找到数字根的闭型表达式。
把所每一位的数字加起来这个操作，可以联想到小学数学的一个经典结论：

$$
\sum_{i=0}^k a_i\times 10^k\equiv \sum_{i=0}^k a_i+\sum_{i=0}^k a_i\times \underbrace{999\dots 9}_k\equiv \sum_{i=0}^k a_i\pmod{9}
$$

其中，$0\le a_i\le 9$，表示一个数的每一位。
这个结论实际上就是在说，$x\bmod 9$ 的结果进行一次把 $x$ 变成 $x$ 每一位数字之和后不变。
那么求数字根的过程中，重复任意次依然不变，所以有 $x$ 与 $x$ 的数字根模 $9$ 同于。
又因为当 $x\not=0$ 时，$x$ 的数字根在 $[1,9]$ 中，所以 $x$ 的数字根 $dr(x)$ 为：

$$
dr(x)=\begin{cases}
 0 & x=0 \\
 x\bmod_19 & x\not=0
\end{cases}
$$

其中，$\bmod_1 9$ 指模 $9$ 的余数，但将余数 $0$ 视为 $9$。
有了数字根的闭型表达式后，就可以思考怎么用数据结构维护了。
可以发现 $\bmod_1 9$ 非常适合在区间末尾加入元素，那么通过在区间末尾加入元素来维护的算法就是~~莫队~~扫描线。
设当前扫描到了位置 $x$，维护 $f_i$ 表示数字根 $i$ 出现在位置 $[f_i,x]$ 且 $f_i$ 尽量大。$f_i$ 的转移很简单，就是 $f_i\to f'_{(i+a_x)\bmod_1 9}$。
再维护一个 $v_i$ 表示所有 $x$ 前面所有取到数字根 $i$ 的区间中左端点最靠后的位置。$v_i$ 的转移也是简单的：$v'_i=\max(v_i,f'_i)$。
最后统一处理右端点为 $x$ 的询问区间。
如果 $v_i$ 大于区间左端点，那么在这个区间中能取到数字根 $i$。
从 $9$ 到 $0$ 检查每个数字根即可。

### 实现

$x\bmod_1 9$ 可以用 $(x-1)\bmod 9+1$ 实现，可以发现这样刚好也可以处理 $x=0$ 的情况。
实现的时候可以直接写 $dr(x)=(x-1)\bmod 9+1$。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,l,r,a[100005],f[10],g[10],v[10],ans[100005][6];
vector<pair<int,int>>t[100005];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i],a[i]=(a[i]-1)%9+1;//将a[i]转为a[i]的数字根
    cin>>q;
    for(int i=1;i<=q;i++)cin>>l>>r,t[r].push_back({l,i}),memset(ans[i],-1,sizeof ans[i]);
    for(int i=1;i<=n;i++)
    {
        memset(g,0,sizeof g);
        for(int j=0;j<=9;j++)
            if(f[j])
            {
                int k=(j+a[i]-1)%9+1;
                g[k]=max(g[k],f[j]);//g相当于题解中的f'
            }
        g[a[i]]=i;
        for(int j=0;j<=9;j++)f[j]=g[j],v[j]=max(v[j],f[j]);
        for(auto [j,id]:t[i])
        {
            int tot{};
            for(int k=9;k>=0&&tot<5;k--)if(v[k]>=j)ans[id][++tot]=k;
        }
    }
    for(int i=1;i<=q;i++,cout<<'\n')for(int j=1;j<=5;j++)cout<<ans[i][j]<<" ";
    return 0;
}
```
