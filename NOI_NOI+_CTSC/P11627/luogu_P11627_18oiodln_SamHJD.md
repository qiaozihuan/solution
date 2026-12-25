$u$ 到 $v$ 必须经过 $t$ 的最短路实际就是以 $t$ 为根时 $u,v$ 的带权深度和，于是当 $t$ 和边权均确定时，此时答案为 $2\times n\times \sum dep_u$。统计每条边的贡献，$(u,v)$ 的贡献即为深度较深的点的子树大小乘边权乘 $2n$，所以确定 $t$ 后可以按照 $siz_u$ 排名贪心设定边权，一个点父边的边权即为其子树大小的排名。

考虑用换根去枚举 $t$，变化一次根只会影响 $O(1)$ 个点的子树大小，同时一段 $siz$ 的排名会变化 $1$，后者求出修改位置的排名后可直接将答案减去或加上这一段的 $siz$ 和。排名可用树状数组维护。

```cpp
#include <bits/stdc++.h>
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
template<typename T,typename ...Args>
inline void read(T &x,Args &...rest){read(x);read(rest...);}
const int N=1e5+10,MOD=998244353;
int n,siz[N],now,tmp[N],t,tot,ans,f[N];
namespace BIT{//求排名的
    int t[N];
    int lowbit(int x){return x&-x;}
    void add(int x,int k){if(x==0)return;for(int i=x;i<=n;i+=lowbit(i))t[i]+=k;}
    int sum(int x){int res=0;for(int i=x;i;i-=lowbit(i))res+=t[i];return res;}
}
namespace BIT2{//求siz和的
    int t[N];
    int lowbit(int x){return x&-x;}
    void add(int x,int k){if(x==0)return;for(int i=x;i<=n;i+=lowbit(i))t[i]+=k;}
    int sum(int x){int res=0;for(int i=x;i;i-=lowbit(i))res+=t[i];return res;}
}
vector<int> g[N];
void init(int u,int fa){
    siz[u]=1;f[u]=fa;
    for(auto v:g[u]) if(v!=fa) init(v,u),siz[u]+=siz[v];
}
void del(int x){
    now-=x*BIT::sum(x)+(BIT2::sum(n)-BIT2::sum(x));
    BIT::add(x,-1);BIT2::add(x,-x);
}
void add(int x){
    BIT::add(x,1);BIT2::add(x,x);
    now+=x*BIT::sum(x);
    now+=BIT2::sum(n)-BIT2::sum(x);
}
void dfs(int u,int fa){
    if(ans<now) ans=now,t=u;
    else if(ans==now&&t>u) t=u;
    for(auto v:g[u]){
        if(v==fa) continue;
        int tmpnow=now;
        del(siz[v]);add(n-siz[v]);
        dfs(v,u);
        del(n-siz[v]);add(siz[v]);
        now=tmpnow;
    }
}
vector<pair<int,pair<int,int> > > e;
int cnt[N];
signed main(){
    read(n);tot=0;
    rep(i,1,n-1){
        int u,v;read(u,v);
        g[u].push_back(v);
        g[v].push_back(u);
        e.push_back({u,{v,i}});
    }
    init(1,0);
    rep(i,1,n) tmp[i]=siz[i];
    sort(tmp+1,tmp+n+1);
    rep(i,1,n){
        ans+=tmp[i]*i;
        BIT::add(tmp[i],1);BIT2::add(tmp[i],tmp[i]);
    }
    t=1;ans-=n*n;now=ans;
    dfs(1,0);
    printf("%lld\n",ans%MOD*2ll*n%MOD);
    printf("%lld\n",t);
    init(t,0);
    memset(BIT::t,0,sizeof(BIT::t));
    rep(i,1,n) BIT::add(siz[i],1);
    for(auto E:e){
        int u=E.first,v=E.second.first;
        if(f[v]==u) swap(u,v);
        printf("%lld ",BIT::sum(siz[u]-1)+cnt[siz[u]]+1);
        cnt[siz[u]]++;
    }
    return 0;
}
```
