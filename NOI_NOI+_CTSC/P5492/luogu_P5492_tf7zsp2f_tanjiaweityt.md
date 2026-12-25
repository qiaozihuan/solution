## 题意解释
给定一个排列，按照贪心顺序选取独立集，如果当前点的邻点被选过则跳过。求选出最大独立集的排列数。

## 思路
观察数据范围发现非常小，考虑直接状压维护答案。 

记 $f_{I}$ 表示 $I$ 这个状态开始，剩下的位置随机排列最后得到最大独立集的概率。  
选过的点的邻点不会被选，也不会改变状态，可以直接不用考虑，而真正会影响状态的点还是在剩下的位置随机排列。  

初始时，对于所有最大独立集 $I$，有 $f_I=1$，最后答案即为 $f_0$。  
考虑如何转移概率。  
记对于一个状态 $I$，它还可以加入而使新状态仍为独立集的所有点为 $A(I)$，即：
$$A(I) = \left\{j \notin I | N(j) \cap I = \varnothing \right\}$$
其中 $N(j)$ 表示 $j$ 的所有邻点构成的点集。  

##
每次转移 $I$ 时，都可以在 $A(I)$ 中任选一个点加在当前排列的最后面。每个候选点被选中的概率相等，转移即为：
$$
\begin{aligned}
f_I &= \dfrac{1}{|A(I)|}\sum\limits_{j \in A(I)}S_{I \cup {j}} & (A(I) \neq \varnothing)
\end{aligned}$$
按 $I$ 掩码从大到小扫一遍转移即可。  

### 如何维护 $A(I)$ 以及最大独立集的大小？
考虑将 $A(I)$ 也用一个二进制掩码 `A[I]` 记录可以转移的点集。初始时 `A[0]=(1<<n)-1`，即所有的点都可以加入。

在转移 $f$ 之前先将所有状态按掩码从小到大扫一遍，假设当前状态为 $I$，$I$ 的二进制最低位为 $v$，记 $J = I\backslash \left\{v\right\}$。  
则 $I$ 合法（此处合法指 $I$ 是原图的一个独立集，不一定是最大独立集）的充要条件是：
- $J$ 合法，且 $v \in A(J)$。
  
同时维护 $A(I) = A(J) \backslash(\left\{v\right\} \cup N(v))$，即加入 $v$ 后删除 $A(J)$ 中所有与 $v$ 相邻的点，以及 $v$ 自己。  

::::info[参考代码]
```cpp line-numbers
ok[0]=1;
A[0]=(1<<n)-1;
int siz=0;
for(int i=1;i<(1<<n);i++)
{
    int j = i&(i-1);
    int b = i&-i;

    ok[i] = (ok[j] && (A[j]&b));
    A[i] = A[j] & ~(b | g[__builtin_ctz(b)+1]);

    if(ok[i])
    {
        siz=max(siz,(int)__builtin_popcount(i));
    }
}
```
这里 `ok[i]` 表示 $i$ 这个状态是否合法，`siz` 记录最大独立集的大小。`b` 就是上文的 $v$。
::::

##

预处 $1 \sim n$ 的逆元，整个做法复杂度：状态判合法 $O(1)$，时间 $O(n2^n)$，空间 $O(2^n)$

::::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N = 21;
const int mod = 998244353;
int n,m;
bool e[N][N];
int g[N];
int inv[N];
int A[1<<N],f[1<<N];
bool ok[1<<N];

int qpow(int x,int k)
{
    int res=1,base=x;
    while(k)
    {
        if(k & 1)   res=res*base%mod;
        base=base*base%mod;
        k>>=1;
    }
    return res;
}

signed main()
{
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    {
        inv[i] = qpow(i,mod-2);
    }
    for(int i=1;i<=m;i++)
    {
        int u,v;
        cin>>u>>v;
        e[u][v]=e[v][u]=1;
    }
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=n;j++)
        {
            if(!e[i][j])    continue;
            g[i] |= (1<<j-1);
        }
    }
    ok[0]=1;
    A[0]=(1<<n)-1;
    int siz=0;
    for(int i=1;i<(1<<n);i++)
    {
        int j = i&(i-1);
        int b = i&-i;

        ok[i] = (ok[j] && (A[j]&b));
        A[i] = A[j] & ~(b | g[__builtin_ctz(b)+1]);

        if(ok[i])
        {
            siz=max(siz,(int)__builtin_popcount(i));
        }
    }
    for(int i=1;i<(1<<n);i++)
    {
        if(ok[i] && __builtin_popcount(i)==siz)
        {
            f[i] = 1;
        }
        if(!ok[i])  f[i]=0;
    }
    for(int i=(1<<n)-1;i>=0;i--)
    {
        if(A[i] == 0)   continue;
        for(int j=1;j<=n;j++)
        {
            if(!(A[i] & (1<<j-1)))  continue;
            f[i] = (f[i]+f[i | (1<<j-1)]) % mod;
        }
        f[i] = f[i]*inv[__builtin_popcount(A[i])]%mod;
    }
    cout<<f[0]<<endl;
    return 0;
}
```
::::
