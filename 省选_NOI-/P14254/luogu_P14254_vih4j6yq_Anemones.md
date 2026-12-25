首先 $1<d_{b_i}\le d_{b_{i+1}}$ 和 $S_1=\bigcap\limits_{i=2}^{k+1} S_i$ 的限制使得选择的 $k$ 个点必须在同一深度。令 $m_i$ 为以点 $i$ 为根的子树 $T$ 的 $\max\limits_{u\in T} d_i$ 值。

由于选择的 $k$ 个点在同一深度，所以我们可以对相同深度的点进行计数。我们从大到小枚举 $m_i$ 的值，令 $t$ 为当前枚举到的相同的 $m_i$ 的个数，$s$ 为比 $m_i$ 大的个数，根据 $S_1=\bigcap\limits_{i=2}^{k+1} S_i$ 可知有两种情况：

- 我们将先钦定一个 $S_1$，然后选择 $S_2$，所以我们选择的这前两棵树必然 $m_i$ 相等，这样就可以满足 $S_1=S_2$，其余点的 $m_i$ 应当大于或等于这两棵树的 $m_i$，注意根节点为 $1$ 的树也是如此。也就是，至少选择两个当前枚举到 $m_i$ 的点，然后剩余的点在 $s+t-2$ 里选，不得选完，否则根节点的那棵树会使得 $S_1=\bigcap\limits_{i=2}^{k+1} S_i$ 不成立。注意，由于是排列，所以这里所指的 $S_2$ 可能存在于任意位置，所以这里的方案数应该容斥计算，即 $A_{s+t-1}^{k-1}-A_{s}^{k-1}$。
- 还有一种情况，就是把 $S_1$ 先钦定，然后 $S_1=\bigcap\limits_{i=2}^{k+1} S_i$ 的成立由根为 $1$ 的树决定。也就是，$k-1=s$，把比当前枚举到 $m_i$ 大的点全选了，那 $m_1$ 就是 $S_1$ 的最大深度，估计很多人都被卡这种情况了？

无论是哪种情况，$t$ 都要至少为 $2$，上述过程可以通过预处理线性求逆元以求得 $A_n^m$，考虑 $m_i\le n$ 可以桶排，时间复杂度 $O(n+ \log p)$，但是我们没有卡 $O(n\log n)$ 做法。

```cpp
#include<bits/stdc++.h>
#include<ext/rope>
using namespace __gnu_cxx;
#define pb push_back
#define fi first
#define se second
#define dbg puts("-------------qaqaqaqaqaqaqaqaqaq------------")
#define pl (p<<1)
#define pr ((p<<1)|1)
#define pii pair<int,int>
#define int long long
#define ull unsigned long long
#define ent putchar('\n')
#define sp putchar(' ')
using namespace std;
const int mod=998244353,inf=LONG_LONG_MAX/4;
const double eps=1e-9;
inline int read(){
    char c=getchar(),f=0;int t=0;
    for(;c<'0'||c>'9';c=getchar()) if(!(c^45)) f=1;
    for(;c>='0'&&c<='9';c=getchar()) t=(t<<1)+(t<<3)+(c^48);
    return f?-t:t;
}
inline void write(int x){
    static int t[35];int tp=0;
    if(x==0) return(void)(putchar('0'));else if(x<0) putchar('-'),x=-x;
    while(x) t[tp++]=x%10,x/=10;
    while(tp--) putchar(t[tp]+48);
}
const int N=1e6+10,RN=1e6;
int n,k,ans;
int fac[N],ifac[N],pre[N];
pii dep[N];
vector<int> to[N];
vector<pii> qaq[N];
inline int qpow(int x,int y){int res=1;while(y){if(y&1) res=res*x%mod;x=x*x%mod;y>>=1;}return res;}
inline int A(int x,int y){if(x<y) return 0;else return fac[x]*ifac[x-y]%mod;}
void init(){
    fac[0]=ifac[0]=pre[0]=1;
    for(int i=1;i<=RN;i++) fac[i]=fac[i-1]*i%mod;
    for(int i=1;i<=RN;i++) pre[i]=pre[i-1]*fac[i]%mod;
    int tmp=qpow(pre[RN],mod-2);
    for(int i=RN;i>=1;i--) ifac[i]=tmp*pre[i-1]%mod,tmp=tmp*fac[i]%mod;
    return;
}
void dfs(int x,int f=0){
    dep[x].fi=dep[x].se=dep[f].fi+1;
    for(auto i:to[x]){
        if(i!=f) dfs(i,x),dep[x].se=max(dep[x].se,dep[i].se);
    }
}
signed main(){
    // freopen("divide.in","r",stdin);
    // freopen("divide.out","w",stdout);
    init();
    n=read(),k=read();
    for(int i=2;i<=n;i++) to[read()].pb(i);
    dfs(1);
    sort(dep+1,dep+n+1);
    for(int i=2;i<=n;i++){
        if(dep[i]!=dep[i-1]) qaq[dep[i].fi].pb({dep[i].se,1});
        else qaq[dep[i].fi][qaq[dep[i].fi].size()-1].se++;
    }
    for(int i=2;i<=n;i++){
        if(qaq[i].empty()) break;
        sort(qaq[i].begin(),qaq[i].end(),greater<pii>());
        int sum=0;
        for(auto [x,cnt]:qaq[i]){
            if(sum+cnt>k&&cnt>=2) ans=(ans+(A(sum+cnt-1,k-1)-A(sum,k-1)+mod)%mod*cnt%mod)%mod;
            if(sum==k-1&&cnt>=2) ans=(ans+cnt*A(k-1,k-1)%mod)%mod;
            sum+=cnt;   
        }    
    }
    write(ans),ent;
    return 0;
}
```
