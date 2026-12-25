## 前言

这么有意思的题居然没人做。

回头搬校内模拟赛里。

## Description

> 给定正整数 $M$、$D$，求满足下列条件的边带权有根树的最大顶点数：
>
> - 边权为正整数。
> - 对于每个点 $x$，**不存在**大小大于 $M$ 的 $x$ 的子节点集合，使得连接 $x$ 与该子节点集合中所有节点的边的边权都相等。
> - 树的直径不超过 $D$。
>
> $1\le M,D\le 10^9$，$\bmod=998244353$。

## Solution

既然是有根树，不妨考虑钦定一个根，给定一些限制所能达到的答案。

设 $f(x)$ 表示以一个节点为根，叶子的深度不超过 $x$，且每个节点的每种边权至多有 $M$ 个儿子时，整棵子树的最大顶点数。

考虑一个根，我们对其添加 $M$ 个儿子，连接边权为 $1$。此时这些子节点的深度限制变为 $x-1$。

同理，加入 $M$ 个连接边权为 $2$ 的儿子，这些子节点的深度限制变为 $x-2$。

一直到加入 $M$ 个连接边权为 $x$ 的儿子，深度限制为 $0$。

![](https://cdn.luogu.com.cn/upload/image_hosting/88tuc1p8.png)

得到式子：

$$
f(x)=
\begin{cases}
1+M\sum\limits_{i=0}^{x-1} f(i) && x>0 \\
1 && x=0
\end{cases}
$$

发挥一下注意力，或者稍微推一下就能得到：

$$
f(x)=(M+1)^x
$$

---

考虑对 $D$ 奇偶性分类讨论一下。

### $D$ 为偶

此时树的直径的中点在一个特定的点上，为了方便，我们记 $R=\frac{D}{2}$。

我们先钦定一个点为这个直径的中点，考虑其子树。

显然，深度限制应该为 $R$，子树内答案最大为 $f(R)$。

直径在其子树内两个深度限制为 $R$ 的子树内取到，$M=1$ 时就是 $R$ 和 $R-1$。

---

还不太够，因为这个点的祖先节点同样可以扩展。

从这个点出发，往上最长可以延一条长度为 $R$ 的链，距这个点的距离为 $k$ 的祖先所对应的深度限制为 $R-k$。

但我们不能直接简单取 $f(R-k)$ 求和相加，因为还有一个**连接边权为 $1$ 的点占了其一个位置**，我们需要把这个占位的贡献减去，即 $f(R-k-1)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/4fyc84db.png)

最终的式子应该是：

$$
f(R)+\sum\limits_{k=1}^{R}(f(R-k)-f(R-k-1))
$$

其中 $f(-1)=0$。你发现这个东西展开之后邻项消掉了，所以还剩：

$$
f(R)+f(R-1)
$$

### $D$ 为奇

记 $R=\lfloor\frac{D}{2}\rfloor$。

首先构造出一个 $f(R)$，考虑祖先链的贡献。

由于 $R$ 向下取整过，因此该点向下延伸的最长路径长度，在父亲节点那里有着一定容错：父亲的答案可以取到 $f(R) - f(R-1)$，而非偶数情况的 $f(R-1) - f(R-2)$。

之后的构造和过程都与偶数情况一致，用同样的方法，我们可以得到最终的答案为 $2\times f(R)$。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

static const unsigned long long mod=998244353;
struct modint{
    // ...
};

modint f(long long m,long long x){return modint(m+1).qpow(x);}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    int T;cin>>T;
    while(T--){
        long long m,d;cin>>m>>d;
        if(~d&1) cout<<f(m,d/2)+f(m,d/2-1)<<"\n";
        else cout<<2*f(m,d/2)<<"\n";
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
