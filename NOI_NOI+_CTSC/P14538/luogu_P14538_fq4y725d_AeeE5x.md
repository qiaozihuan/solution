## 前言

对上脑电波了，成功击杀了紫色交互题。

好玩。

## Description

> 交互库隐藏了一个长为 $N+1$、值域为 $[0,N-1]$ 的序列 $a$，其中 $N$ 个数有 $N-1$ 个数出现了一次，且恰有 $1$ 个数出现了两次。
>
> 你可以询问 $S\ x$ 表示询问下标集合 $S$ 中，是否存在 $i\in S$，$a_i=x$。
>
> $N=99$。你需要在 $260$ 次询问内，回答出现了两次的那个数的值。
>
> 

## Solution

考虑暴力，依次对每个位置询问它是不是 $i$ 并记录此位的值。

期望得分 $5$ 分。

---

考虑二分或递归状物，`solve(l, r, T)` 表示计算区间为 $[l,r]$，且区间中值域集合为 $T$，其中保证 $|T|+1 = r-l+1$。

我们先取 $\mathrm{mid}$，考虑对 $T$ 中的每个数依次询问其是否在 $[l,\mathrm{mid}]$ 中出现过，得到其子集 $L$。

然后考虑 $|L|$ 和左侧区间长度 $\mathrm{mid}-l+1$ 的关系：

- 若 $|L|+1 = \mathrm{mid}-l+1$，则说明左侧区间有一个数出现了两次，则说明答案在左侧，为 `solve(l, mid, L)`。
- 若 $|L| = \mathrm{mid}-l+1$，说明左侧区间没有出现两次的数。

这种情况没办法快速得到答案，我们考虑枚举 $L$ 中的每一个数是否在 $[\mathrm{mid}+1,r]$ 中出现过。

此时继续分类讨论：

- 若出现过，则说明出现两次的数分属两个区间，答案为出现过的数。
- 若没有出现过，则说明出现两次的数都在右侧区间，答案为 `solve(mid + 1, r, T - L)`。其中 `T - L` 为 $L$ 关于 $T$ 的补集。

---
 
取 $\mathrm{mid} = \frac{l+r}{2}$，交一发得到 $81$ 分。

算一下得到最坏情况下询问次数为 $\frac{3n}{2} + \frac{3}{4} + \frac{3n}{8} + \ldots = 3n$。

$3n = 297 > 260$，实际最大询问次数 $289$！怎么办？

想了好久，发现没办法从策略上优化了，正好注意到答案在左边还是右边对应的询问次数不太平衡——考虑动一下 $\mathrm{mid}$ 的取值。

设左侧区间的取样比例为 $k$：

- 选择左侧作为答案的询问次数为 $G(n) = n + G(kn)$。
- 选择右侧作为答案的询问次数为 $H(n) = n + kn + H((1-k)n)$。

这个是不好算的，所以我们经过实践发现 $k\approx 0.6$ 较优，大致取 $\mathrm{mid} = \frac{2l+3r}{5}$ 即可，测试点中最大询问次数为 $257$。

## Code

事实上，如果你能列出方程来解的话，你会发现最优的分割比约为 $0.618$。

:::success[代码]
```cpp
#include<vector>
using namespace std;

bool chiedi(vector<int> S, int x);

bool query(int l,int r,int v){
    vector<int> c;
    for(int i=l;i<=r;i++) c.push_back(i);
    return chiedi(c,v);
}

int solve(int l,int r,vector<int> v){
    if(l==r) return -1;

    int mid=(l*2+r*3)/5;

    vector<int> appear_in_left,not_apper_in_left;
    for(int x:v) if(query(l,mid,x)) appear_in_left.push_back(x);
    else not_apper_in_left.push_back(x);

    if((int)appear_in_left.size()==(mid-l)){
        return solve(l,mid,appear_in_left);
    }else{
        for(int x:appear_in_left) if(query(mid+1,r,x)) return x;
        return solve(mid+1,r,not_apper_in_left);
    }
}

int delibera(int n){
    vector<int> v;
    for(int i=0;i<n;i++) v.push_back(i);
    return solve(0,n,v);
}
```
:::
