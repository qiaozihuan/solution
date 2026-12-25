### 题意：
- 给定一棵带权树，首先你需要确定一种删边方案，使权值最大。设第 $i$ 次删边操作删除了边 $e_i$，$e_i$ 边权为$c_{e_i}$，设其将原所在连通块分成的两个连通块分别为 $L,R$，那么这次操作的贡献为：$w=|V_R|\times |V_L| \times c_{e_i} \times 2$。再次基础上最小化 $ \sum i\times c_{e_i}$。
- 第二，每次删边后 $$x\in V_L,v_x\gets v_x+|V_R|c_{e_i},y\in V_R,v_y\gets v_y+|V_L|c_{e_i}$$。再次基础上你需要支持全局查询权值和，单点覆盖。
### 做法：
- 首先考虑第一步如何贪心的规划可以使方案最优。一个比较明显的观察，对于每个点来说他一定会总计被增加 $n-1$ 次边权，这里边可以一样。反过来考虑所有边总共可以修改 $n \times (n-1)$ 个点。所以我们一定想尽量要边权大的边更多的出现。于是我们按边权从大往小排序，即可完成第一问，把删边倒过来跑一遍最大生成树即可。
- 接下来我们考虑如何支持修改。由于强制在线，我们不能再跑最大生成树，我们应该跑一遍重构树，把边拉出来向点连边。这有一个很好的性质，那就是原图上的点在重构树上都为叶子，而边点都是祖先，这样建出来的树的在每一刻每一个连通块都是一个子树，这样方便我们进行区间修改和查询。这样我们便可以支持操作，复杂度 $O(n \log n)$。
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=2e5+10;
int n;
struct edge{
    int u,v,id;
    ll c;
}a[MAXN];
struct BIT{
    ll t[MAXN];
    int lowbit(int x){
        return x&-x;
    }
    void add(int x,ll y){
        for(int i=x;i<=2*n;i+=lowbit(i)) t[i]+=y;
    }
    ll sum(int x){
        ll res=0;
        if(!x) return 0;
        for(int i=x;i;i-=lowbit(i)) res+=t[i];
        return res;
    }
}bit;
int dfn[MAXN],sz[MAXN],tim;
ll wx[MAXN],wy[MAXN];
int u[MAXN],v[MAXN],rev[MAXN];
ll s[MAXN];
vector<int>vec[MAXN];
struct DSU{
    int fa[MAXN],sz[MAXN],cnt;
    void init(){
        iota(fa+1,fa+1+n,1);
        fill(sz+1,sz+1+n,1);
        cnt=n;
    }
    int find(int x){
        return (fa[x]==x?x:(fa[x]=find(fa[x])));
    }
    void merge(int x,int y,int i,int w){
        x=find(x);y=find(y);
        u[i]=fa[x];v[i]=fa[y];
        wx[i]=sz[y];wy[i]=sz[x];s[i]=w;
        ++cnt;fa[x]=fa[y]=fa[cnt]=cnt;
        sz[cnt]=sz[x]+sz[y];
        vec[cnt].push_back(x);vec[cnt].push_back(y);
    }
}dsu;
void dfs(int now){
    dfn[now]=++tim;sz[now]=1;rev[tim]=now;  
    for(int to:vec[now]) {
        dfs(to);sz[now]+=sz[to];
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    cin>>n;dsu.init();
    for(int i=1;i<n;i++) cin>>a[i].u>>a[i].v>>a[i].c,a[i].id=i;
    sort(a+1,a+n,[&](edge x,edge y){return (x.c^y.c)?x.c<y.c:x.id>y.id;});
    for(int i=1;i<n;i++){
        int x=a[i].u,y=a[i].v;
        dsu.merge(x,y,n-i,a[i].c);
    }dfs(2*n-1);
    ll ans=0;ll res=0;
    for(int i=1;i<n;i++){
        ll x,w;cin>>x>>w;x^=ans,w^=ans;ans+=2ll*wx[i]*s[i]*wy[i];
        bit.add(dfn[u[i]],wx[i]*s[i]);bit.add(dfn[u[i]]+sz[u[i]],-wx[i]*s[i]);
        bit.add(dfn[v[i]],wy[i]*s[i]);bit.add(dfn[v[i]]+sz[v[i]],-wy[i]*s[i]);
        ll val=bit.sum(dfn[x]);bit.add(dfn[x],-val+w);bit.add(dfn[x]+1,val-w);
        ans+=-val+w;res^=ans;
    }cout<<res;
    return 0;
}
```
