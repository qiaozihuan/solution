两个操作互相不影响，钦定先做操作二后做操作一。将操作一转化为差分值（自身点权减父结点点权）加一，显然，能只通过操作一使点权全变为 $0$ 的条件为每个点的差分均小于等于 $0$，且根的点权小于等于 $0$。

操作一和操作二不会使除根节点以外的差分值减少，因此若初始局面下存在非根节点差分值为正则无解。

在保证每个点的差分值小于等于 $0$ 下，要尽可能使根节点的点权最小，于是设 $f_u$ 为 $u$ 的子树中保证该条件下最多能做几次操作二。

考虑如何从 $f_v$ 推出 $f_u$。设 $d_v=a_u-a_v$，每在子树 $v$ 中做一次操作二，会使除 $d_v$ 外的所有 $d$ 减一，转化为如下问题：

> 有 $n$ 堆石子，第 $i$ 堆有 $d_i$ 个。每次选 $n-1$ 堆，各拿一个，并要求第 $i$ 堆最多不选 $f_i$ 次，问最多拿几次石子。

将操作转化为从每堆石子中拿一个再选一堆放回去，二分操作次数 $x$，判断 $\max(0,x-d_i)$ 的和是否大于 $x$、$x-d_i$ 是否大于 $f_i$，均不成立则 $x$ 合法。最终二分出的值即为当前节点的 $f_u$ 的值。

最后判断 $f_1$ 是否不小于 $a_1$ 即可。

```cpp
#include "bits/stdc++.h"
#define int long long
#define rep(i,k,n) for(int i=k;i<=n;++i)
#define per(i,n,k) for(int i=n;i>=k;--i)
using namespace std;
template<typename T>
inline void read(T &x){
	x=0;int f=1;char c=getchar();
	for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
	for(;isdigit(c);c=getchar()) x=(x<<3)+(x<<1)+(c-'0');
	x*=f;
}
const int N=1e6+10,INF=1e12;
int c,T;
int n,a[N],f[N];
vector<int> g[N];
bool ck(int u,int mid){
    int sum=0,sum2=0;
    for(auto v:g[u]){
        int need=max({0ll,mid-(a[u]-a[v])});
        if(need>f[v]) return 0;
        sum+=need;
    }
    return sum<=mid;
}
void dfs(int u){
    if(!g[u].size()){f[u]=INF;return;}
    int l=0,r=0;
    for(auto v:g[u]){dfs(v),r+=f[v];}
    while(l<=r){
        int mid=(l+r)>>1;
        if(ck(u,mid)) l=mid+1;
        else r=mid-1;
    }
    f[u]=r;
}
void solve(){
    read(n);
    rep(i,1,n) g[i].clear();
    rep(i,2,n){
        int fa;read(fa);
        g[fa].push_back(i);
    }
    rep(i,1,n) read(a[i]);
    rep(i,1,n) for(auto v:g[i]){
        if(a[i]<a[v]){printf("Shuiniao\n");return;}
    }
    dfs(1);
    if(f[1]<a[1]){printf("Shuiniao\n");return;}
    else{printf("Huoyu\n");return;}
}
signed main(){
    read(c);read(T);
    while(T--) solve();
	return 0;
}
```
