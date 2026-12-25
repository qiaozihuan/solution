想起了 24 年的超速检测。

根据区间覆盖的贪心结论，最终选出来的点一定会是某些区间的右端点。

先按照右端点排序，考虑设计 dp 状态 $f_{i,j}$ 表示当前选择了第 $i$ 个区间的右端点，总共选了 $j$ 个点能覆盖区间个数的最大值。显然有转移 $f_{i,j}= \max _{k=0}^{i-1} f_{k,j-1}+w(k,i)$，其中 $w(k,i)$ 表示在选了 $k$ 的右端点后再选择 $i$ 能产生的贡献，朴素转移枚举三维的复杂度为 $O(n^2\times k)$，瓶颈在于枚举 $k$。

考虑怎么优化，首先枚举 $i$ 和 $j$ 这两维显然不能被省略，也就是只能优化枚举 $k$。考虑先固定 $j$（已选点数），让 $i$（当前选择的区间索引）从 $1$ 枚举到 $n$。我们尝试用线段树来动态维护所有 $k \in [0, i-1]$ 的 $f_{k,j-1} + w(k,i)$ 的值。

关键在于分析 $w(k,i)$ 的**增量变化**。对于一个给定的原始区间 $x$（设其左右端点为 $l_x, r_x$），它要对 $w(k,i)$ 产生 $+1$ 的贡献，必须同时满足两个条件：

1. **被当前点覆盖**：$l_x \le s_i.r \le r_x$。因为序列已按右端点排序，当 $i \le x$ 时 $s_i.r \le r_x$ 天然成立，故只需 $s_i.r \ge l_x$；
2. **不被上一个点覆盖**：$s_k.r < l_x$。

由于序列按 $r$ 单调递增，我们可以二分找到**第一个**满足 $s_L.r \ge l_x$ 的区间索引 $L$。
那么，条件 2 就等价于 $k < L$。
而条件 1 意味着，只有当当前枚举的 $i$ 落在区间 $[L, x]$ 内时，区间 $x$ 才会被 $s_i.r$ 覆盖。

然后运用扫描线的思维

- 当 $i$ 扫描到 $L$ 时，区间 $x$ 开始“生效”。它会对线段树中 $k \in [0, L-1]$ 的所有位置产生 $+1$ 的贡献。

- 当 $i$ 扫描到 $x + 1$ 时，区间 $x$ “失效”（当前点已超出其右端点）。它需要对线段树中 $k \in [0, L-1]$ 的所有位置产生 $-1$ 的贡献以撤销影响。

因此，我们可以预处理出所有区间的“生效”与“失效”事件。在枚举 $i$ 时，先处理位置 $i$ 的所有事件（对线段树的 $[0, L-1]$ 区间进行加减），然后直接查询线段树区间 $[0, i-1]$ 的最大值，即可在 $O(\log n)$ 的时间内完成 $f_{i,j}$ 的转移。

总时间复杂度优化至 $O(nk \log n)$，配合滚动数组可将空间复杂度降至 $O(n)$。

Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=10010;
int n,k,f[2][N],ans;
struct Section{
    int l,r;
    friend bool operator<(Section x,Section y){
        return x.r<y.r;
    }
}s[N];
struct Node{
    int pos,d;
};
vector<Node> md[N];
struct Segmentree{
    int maxn,lazy;
}t[4*N];
void build(int q,int l,int r){
    t[q].maxn=t[q].lazy=0;
    if(l==r) return ;
    int mid=(l+r)/2;
    build(q*2,l,mid);
    build(q*2+1,mid+1,r);
}
void maketag(int q,int d){
    t[q].maxn+=d;
    t[q].lazy+=d;
}
void pushdown(int q){
    maketag(q*2,t[q].lazy);
    maketag(q*2+1,t[q].lazy);
    t[q].lazy=0;
}
void modify(int q,int l,int r,int L,int R,int d){
    if(L<=l&&r<=R){
        maketag(q,d);
        return ;
    }
    pushdown(q);
    int mid=(l+r)/2;
    if(L<=mid) modify(q*2,l,mid,L,R,d);
    if(R>mid) modify(q*2+1,mid+1,r,L,R,d);
    t[q].maxn=max(t[q*2].maxn,t[q*2+1].maxn);
}
int query(int q,int l,int r,int L,int R){
    if(L<=l&&r<=R) return t[q].maxn;
    pushdown(q);
    int mid=(l+r)/2;
    int maxn=0;
    if(L<=mid) maxn=max(maxn,query(q*2,l,mid,L,R));
    if(R>mid) maxn=max(maxn,query(q*2+1,mid+1,r,L,R));
    return maxn;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>k;
    k=min(n,k);
    for (int i=1;i<=n;i++) cin>>s[i].l>>s[i].r;
    sort(s+1,s+1+n);
    for (int i=1;i<=n;i++){
        int L=-1,l,r;
        l=1,r=n;
        while(l<=r){
            int mid=(l+r)/2;
            if(s[mid].r>=s[i].l){
                L=mid;
                r=mid-1;
            } else l=mid+1;
        }
        md[L].push_back({L-1,1});
        md[i+1].push_back({L-1,-1});
    }
    for (int i=1;i<=k;i++){
        build(1,0,n);
        for (int j=0;j<=n;j++) modify(1,0,n,j,j,f[(i-1)&1][j]);
        for (int j=1;j<=n;j++){
            for (Node nw:md[j]) modify(1,0,n,0,nw.pos,nw.d);
            f[i&1][j]=query(1,0,n,0,j-1);
            ans=max(ans,f[i&1][j]);
        }
    }
    cout<<ans<<"\n";
}
```
