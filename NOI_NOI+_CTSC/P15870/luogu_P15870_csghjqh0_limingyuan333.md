### 题意：

选择任意初始体积 $V$，对于原序列做一遍取数操作，形如剩余体积大于等于物品体积就取，否则不取，求本质不同取数方案个数。

### 思路：

首先我们发现这题没有取模，这意味着答案比较小。进一步，我们可以发现答案的上界应该是 $1 + \sum_ {i=1}^{n} a_i$，令 $S= \sum_{i=1}^{n} a_i$。

我们首先的想法是暴力枚举每一个初始数，然后模拟一遍，当剩下的数字恰好为 $0$ 时，记入答案。

但我们发现这个太蠢了，一段值域会对应一个答案，我们完全可以对于整个值域直接一起维护。首先我们存在一个结论是对于当前扫到的位置可以取到的数一定是一段前缀，我们考虑证明它：

首先最开始我们可以取的数是 $[0,S]$，这是一个前缀。

对于新出现的一个数 $x$，当区间右端点 $R < x$ 时，这个区间不发生改变。否则，区间变为 $[0,R-x]$，这两个都是前缀，所以我们证明了取到的也一定是一个前缀。

显然，对于每一种区间对应着一种方案，最后只需要记录扫到最后时的区间个数即可。

我们考虑我们维护的这个东西是：

- 值域上区间求和，这个可以平衡树分裂的时候直接算。
- 区间平移区间加，这个可以用平衡树有交并算。

于是我们在 $O(n \times \log ^2 n)$ 的复杂度完成了本题，瓶颈再与平衡树有交并。

### 代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=2e5+10;
int a[MAXN],f[MAXN],g[MAXN],RT;
mt19937 rd(time(0));
struct FHQ{
    int sz[MAXN],ls[MAXN],rs[MAXN],w[MAXN],rk[MAXN],cnt[MAXN],tag[MAXN],tot;
    void push_up(int p){
        sz[p]=sz[ls[p]]+sz[rs[p]]+cnt[p];
    }
    void down(int p,int v){
        tag[p]+=v;w[p]-=v;
    }
    void push_down(int p){
        if(!tag[p]) return ;
        down(ls[p],tag[p]);down(rs[p],tag[p]);
        tag[p]=0;
    }
    void split(int p,int &a,int &b,int k){
        if(!p) return a=0,b=0,void();
        push_down(p);
        if(w[p]<=k) a=p,split(rs[p],rs[a],b,k);
        else b=p,split(ls[p],a,ls[b],k);
        push_up(p);
    }
    int merge(int a,int b){
        if((!a)||(!b)) return a|b;
        if(rk[a]>rk[b]) swap(a,b);
        int l,mid,r;
        push_down(a);push_down(b);
        split(b,l,r,w[a]-1);
        split(r,mid,r,w[a]);
        if(mid) cnt[a]+=cnt[mid];
        ls[a]=merge(ls[a],l);
        rs[a]=merge(rs[a],r);
        push_up(a);return a;
    }
    void node(int x,int v){
        ++tot;w[tot]=x;cnt[tot]=v;rk[tot]=rd();
    }
    void solve(int w){
        int l,r;
        split(RT,l,r,w-1);
        node(w-1,sz[r]);down(r,w);
        RT=merge(merge(l,tot),r);
    }
}fhq;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    int n;cin>>n>>n;int S=0,rs=0;
    for(int i=1;i<=n;i++) cin>>a[i],S+=a[i];
    RT=1;fhq.node(S,1);
    for(int i=1;i<=n;i++) fhq.solve(a[i]);
    cout<<fhq.sz[RT];
    return 0;
}
```
