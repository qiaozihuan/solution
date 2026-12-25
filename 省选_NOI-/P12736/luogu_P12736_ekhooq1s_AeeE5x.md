## 前言

ST 表科技 2。

这是 ST 表科技还是并查集科技？

---

什么叫这是经典 Trick？？？

## Solution

考虑并查集。

但是朴素是 $O(nm)$ 的，肯定不行。

考虑 ST 表状的倍增式并查集，能处理区间合并一类操作。

设 $f_{k,i}$ 表示从 $i$ 开始的长度为 $2^k$ 的区间的父亲节点。这里父亲节点的定义和并查集一样。

这样每个区间相等的限制，都可以转化成合并在 ST 表上的极大的四个区间，这部分是平凡的。

考虑一个大区间和另一个区间相同，那么把它拆成两个小区间，小区间对应的也和另外两个小区间相同。

这里拆分是简单的，因此我们从高到低做一个 pushdown 状的操作，最后的 $fa_0$ 就是最终的并查集。

统计答案不说了。

时间复杂度 $O((n+m)\log n)$。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

int n,m;

int lgn[500010];
int fa[22][500010];
int find(int dep,int x){while(fa[dep][x]!=x) x=fa[dep][x]=fa[dep][fa[dep][x]];return x;} 
void merge(int dep,int x,int y){
    x=find(dep,x),y=find(dep,y);
    if(x==y) return;
    fa[dep][x]=fa[dep][y];
}

void stpushdown(){
    for(int dep=21;dep>=1;dep--) for(int x=1;x+(1<<dep)-1<=n;x++){
        int y=find(dep,x);
        merge(dep-1,x,y),merge(dep-1,x+(1<<(dep-1)),y+(1<<(dep-1)));
    }
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m;
    for(int i=2;i<=n;i++) lgn[i]=lgn[i>>1]+1;
    for(int dep=0;(1<<dep)<=n;dep++) for(int i=1;i+(1<<dep)-1<=n;i++) fa[dep][i]=i;

    for(int t=1;t<=m;t++){
        int l,r,c;cin>>l>>r>>c;
        int plen=lgn[c];
        merge(plen,l,r),merge(plen,l+c-(1<<plen),r+c-(1<<plen));
    }
    stpushdown();

    int ans=0;
    for(int i=1;i<=n;i++) if(find(0,fa[0][i])==i) ans++;
    cout<<ans<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
