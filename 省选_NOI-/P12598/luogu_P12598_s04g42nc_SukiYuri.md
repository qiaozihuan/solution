### 鲜花

这是一个在线做法。


~~这大概是我中考之前最后一篇题解了，虽然比较内容比较 trivial，但还是希望能够通过。~~

## 分析

[NicoDafaGood](https://www.luogu.com.cn/user/22129) 大神曾经说过，莫队是可以做到在线的，将询问看作二维平面上的点，我们可以在平面上取 $O(n)$ 个关键点，通常我们会取这些关键点为 $O(\sqrt{n})$ 个块的左右端点，这样使得每个询问道这些点的最短距离不超过 $O(\sqrt{n})$。但是这样通常需要花费 $O(n^2)$ 的空间，是无法接受的。

但是对于这一题，我们可以发现任意时刻满足 $c(x)\ne 0$ 的 $x$ 只有 $O(\sqrt{n})$ 个，因此我们只需要存下每个关键点出现的 $x$ 分别是多少以及对应 $c(x)$ 的数值即可。 

对于查询，我们可以暴力统计散块中元素出现的个数，设 $a_i$ 在散块中出现次数为 $f_{a_i}$，在整块中出现的次数为 $g_{a_i}$，那么 $a_i$ 就会令 $c(g_{a_i})\leftarrow c(g_{a_i})-1,c(f_{a_i}+g_{a_i})\leftarrow c(f_{a_i}+g_{a_i})+1$ 因此我们还要为每个 $a_i$ 做一个整块的前缀和以快速计算 $a_i$ 在整块中出现次数。空间 $O(n\sqrt{n})$。

实现比较卡常，注意维护不为 $0$ 的 $x$ 不要用 `bitset`，要用链表维护，对于询问可以开一个栈记录所有出现过的 $x$。当然如果你对于你的常数比较自信，可以随便写。可能是我常数太大了。

参数要吉祥，块长设为 `388` 时的效率较高。

## 代码

```cpp
#include "cstdio"
#include "iostream"
#include "vector"
#include "algorithm"
#include "cstring"
#include "utility"
#define pc putchar_unlocked
#define gc getchar_unlocked
static inline int rd() {
	int num=0;
    bool fg=true;
	char c=gc();
	for (;c<'0'||c>'9';c=gc())
        if (c=='-')fg=false;
	for ( ;c>='0'&&c<='9';c=gc())
        num=(num<<3)+(num<<1)+(c&15);
	if(fg)return num;
    return ~(num-1);
}
void wt(const int &x) {
    if(x>9) wt(x/10);
    pc(x%10|48);
}
using namespace std;
const int maxn=2e5+5,len=388;
vector<pair<int,int> > st[maxn/len+2][maxn/len+2];
int a[maxn],c[maxn],rk[maxn],num[maxn],bel[maxn],sum[maxn][maxn/len+2],pre[maxn],nxt[maxn],stk[maxn],top;
bool vis[maxn];
int main() {
    int n=rd(),m=rd(); nxt[0]=n+1;
    auto lik=[&](int u,int v)->void{
        pre[v]=u; nxt[v]=nxt[u];
        pre[nxt[u]]=v; nxt[u]=v;
    };
    auto cut=[&](int u)->void{
        pre[nxt[u]]=pre[u];
        nxt[pre[u]]=nxt[u];
    };
    auto add=[&](int x)->void{
        if(!c[++num[x]]++) lik(num[x]-1,num[x]);
        if(!--c[num[x]-1]) cut(num[x]-1);
    };
    for(int i=1;i<=n;++i) a[i]=rd(),rk[i]=a[i],bel[i]=i/len;
    sort(rk+1,rk+n+1); int cnt=unique(rk+1,rk+n+1)-rk-1;
    for(int i=1;i<=n;++i) {
        a[i]=lower_bound(rk+1,rk+cnt+1,a[i])-rk;
        for(int j=bel[i];j<=bel[n];++j) ++sum[a[i]][j+1];
    }
    for(int i=0;i<=bel[n];++i) {
        int pos=max(1,i*len); c[0]=n+1;
        for(int j=i;j<=bel[n];++j) {
            int r=min((j+1)*len-1,n);
            while(pos<=r) add(a[pos++]);
            for(int u=nxt[0];u<=n;u=nxt[u]) st[i][j].push_back({u,c[u]});
        }
        nxt[0]=n+1; memset(c,0,sizeof c); memset(num,0,sizeof num);
    }
    while(m--) {
        int l=rd(),r=rd();
        int _l=(bel[l]+1)*len,_r=(bel[r])*len-1;
        if(_l>_r) {
            for(int i=l;i<=r;++i) add(a[i]);
            int ans=0;
            for(int u=nxt[0];u<n;u=nxt[u]) ans=max(ans,u*c[u]),c[u]=0;
            for(int i=l;i<=r;++i) num[a[i]]=0; nxt[0]=n+1;
            cout<<ans<<'\n'; continue;
        }
        // cout<<l<<" "<<r<<" "<<_l<<" "<<_r<<'\n';
        for(auto [u,w]:st[_l/len][_r/len]) c[stk[++top]=u]=w,vis[u]=1;
        for(int i=l;i<_l;++i) ++num[a[i]];
        for(int i=_r+1;i<=r;++i) ++num[a[i]];
        auto mod=[&](int x)->void {
            int cur=sum[x][bel[_r]+1]-sum[x][bel[_l]];
            --c[cur]; cur+=num[x]; num[x]=0;
            if(!c[cur]++) if(!vis[cur]) stk[++top]=cur,vis[cur]=1;
        };
        for(int i=l;i<_l;++i) if(num[a[i]]) mod(a[i]);
        for(int i=_r+1;i<=r;++i) if(num[a[i]]) mod(a[i]);
        int ans=0;
        while(top) {
            ans=max(ans,c[stk[top]]*stk[top]);
            c[stk[top]]=vis[stk[top]]=0; --top;
        }
        wt(ans); pc('\n');
    }
    return 0;
}
```

顺带一提，这题有个 `bitset` 的简单做法，就是用 `bitset` 存下所有不为 $0$ 的 $x$，查询用 `_Find_next()` 函数暴力跳就行了，代码 1 k 多一点。

中考 RP ++ 。
