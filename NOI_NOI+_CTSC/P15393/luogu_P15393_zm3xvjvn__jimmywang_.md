此处是 xor FWT，IFWT 和 FWT 完全一样，只差了常数，而且刚好要求输出 $2^n$ 倍，所以就是正着做一遍 FWT。

观察评分，要求用不多于 $4\times2^n$ 次加法，普通 FWT 是 $O(n2^n)$ 次，直接交上去有 31 分。

回忆 FWT 咋做的，$\operatorname{FWT}([f_0,f_1])=[\operatorname{FWT}(f_0)+\operatorname{FWT}(f_1),\operatorname{FWT}(f_0)-\operatorname{FWT}(f_1)]$。

考虑二分。设函数 $work(l,r,p)$ 表示区间 $[l,r]$ 中，下标不超过 $p$ 且最大的下标对应的答案。注意此处我们想要保证每层都是正确的 FWT 数组，所以在往下做的时候，如果往左边走，那就要把当前数组前一半和后一半加起来，否则相减。

设中点为 $mid$。显然如果 $mid\le p$，直接返回 $work(l,mid,p)$ 中，这是平凡的。

否则，左半区间一定是满的，我们先求出右半区间的答案，如果左半区间全 0（这个等价于 $f_i=-f_{i+len}$，可以不消耗加法完成判断）或右半区间已有答案，则直接返回。否则返回左半区间的答案。边界条件为 $l=r$，如果此时 $f_l=0$ 那就返回 0，否则返回自己。

这样就过了，下面证明一下加法次数是对的。

容易发现进入左半或右半均会消耗 $\frac{r-l+1}{2}$ 次加法。如果所有地方都是单侧递归那就是对的，总次数是 $\frac{1}{2}(2^n+2^{n-1}+\dots)=2^n-1$。不对的地方在两侧都会递归，当且仅当左边不是全 0 且右边全 0 的时候才会触发。此时分析右边，全 0 意味着往右递归一次以后，接下来都不会进入左区间。所以这个往右递归的总加法次数不超过 $r-l+1$。往左边的话就是正常做了，可以看作本来就是要走左边，用 $r-l+1$ 次额外的加法确定了右边不用走。此时满打满算额外的加法次数也只有 $2^n+2^{n-1}+\dots=2^{n+1}-1$，总次数不超过 $3\times 2^n$，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define f(i,a,b) for(int i=a;i<=b;i++)
S *g;
S work(int l,int r,int p){
  // std::cerr<<l<<" "<<r<<" "<<p<<std::endl;
  if(l==r){
    if(isempty(g[l]))return emptyinfo;
    return g[l];
  }
  int mid=l+r>>1;
  ll len=(mid-l+1);
  if(mid>=p){
    f(i,l,mid)g[i]=g[i]+g[i+len];
    return work(l,mid,p);
  }
  bool fl=1;
  f(i,l,mid){
    if(!(g[i]==(-g[i+len])))fl=0;
  }
  vector<S>tmp;tmp.clear();
  f(i,mid+1,r)tmp.push_back(g[i]),g[i]=-g[i]+g[i-len];
  S t=work(mid+1,r,p);
  if(fl||!(t==emptyinfo))return t;
  f(i,l,mid)g[i]=g[i]+tmp[i-l];
  return work(l,mid,p);
}
S solve(int n, S *f, int p) {
  g=f;
  return work(0,(1<<n)-1,p);
}
```
