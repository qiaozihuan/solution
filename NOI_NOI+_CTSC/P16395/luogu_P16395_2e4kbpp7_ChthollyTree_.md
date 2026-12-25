非常恶劣的拼好题，不知道为什么是紫。

前置知识：主席树，树上差分，线段树二分。

不难想到用主席树，树上每个点处的线段树维护该点到根的路径上恒星数量的出现次数。

于是查询 $x\to y$ 的路径时，就可以用 $x$  和 $y$ 处的线段树减去两个点的 LCA 和 LCA 的父亲的线段树得到这条路径上不同恒星数量的出现次数。

然后考虑在线段树二分，递归寻找有哪些数量出现次数大于 $\frac{|S|}{k}$ 。具体做法是分别递归两侧区间中出现次数的和大于 $\frac{|S|}{k}$ 的。

具体实现：

```cpp
//a为 x 点的主席树上的点，b,c,d 分别为 y,lca(x,y),fa[lca(x,y)]的主席树上的对应点
void query(int a,int b,int c,int d,int l,int r,int k)
{
    if(sum[a]+sum[b]-sum[c]-sum[d]<k) return;
    if(l==r)
    {
        ans.pb(l);
        //cout<<sum[a]+sum[b]-sum[c]-sum[d]<<" "<<k<<"\n";
        return;
    }
    int ls=sum[lc[a]]+sum[lc[b]]-sum[lc[c]]-sum[lc[d]],rs=sum[rc[a]]+sum[rc[b]]-sum[rc[c]]-sum[rc[d]];
    int mid=l+r>>1;
    if(ls>=k) query(lc[a],lc[b],lc[c],lc[d],l,mid,k);
    if(rs>=k) query(rc[a],rc[b],rc[c],rc[d],mid+1,r,k);
}
```

不难发现这样最多是 $O(k\log_{2}{n})$ 的于是总体时间复杂度是 $\mathcal O(n\log n+q\log n+\sum_{k}\log n)$。

完整代码：

```cpp
#include <unordered_map>
#include <algorithm>
#include <iostream>
#include <utility>
#include <cstring>
#include <vector>
#include <bitset>
#include <string>
#include <stack>
#include <queue>
#include <cmath>
#include <map>
#include <set>

#define ios ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define c1(x) __builtin_popcount(x)
#define uint unsigned long long
#define lowbit(x) x&-x
#define int long long
#define i128 __int128
#define pb push_back
#define db double

using namespace std;

typedef pair<int,int> pii;
typedef pair<db,db> pdd;

template<class T> 
void read(T &a,bool f=0,char ch=getchar()) 
{
    for(a=0;ch<'0'||ch>'9';ch=getchar()) ch=='-' ?f=1:0;
    for (;ch>='0'&&ch<='9';ch=getchar()) a=(a<<3)+(a<<1)+(ch-'0');
    a=f?-a:a;
}

template<class T,class... Y>
void read(T &t,Y &... a) 
{ 
    read(t);read(a...); 
}

const int N=1e5+10,M=N<<5;
int n,q,s[N],rt[N],dep[N],sum[M],lc[M],rc[M],tot,fa[N][20];
vector<int> g[N];
vector<int> ans;

int modify(int u,int l,int r,int p)
{
    int v=++tot;
    sum[v]=sum[u]+1;lc[v]=lc[u];rc[v]=rc[u];
    if(l==r) return v;
    int mid=l+r>>1;
    if(p<=mid) lc[v]=modify(lc[u],l,mid,p);
    else rc[v]=modify(rc[u],mid+1,r,p);
    return v;
}

void query(int a,int b,int c,int d,int l,int r,int k)
{
    if(sum[a]+sum[b]-sum[c]-sum[d]<k) return;
    if(l==r)
    {
        ans.pb(l);
        //cout<<sum[a]+sum[b]-sum[c]-sum[d]<<" "<<k<<"\n";
        return;
    }
    int ls=sum[lc[a]]+sum[lc[b]]-sum[lc[c]]-sum[lc[d]],rs=sum[rc[a]]+sum[rc[b]]-sum[rc[c]]-sum[rc[d]];
    int mid=l+r>>1;
    if(ls>=k) query(lc[a],lc[b],lc[c],lc[d],l,mid,k);
    if(rs>=k) query(rc[a],rc[b],rc[c],rc[d],mid+1,r,k);
}

void dfs(int u,int f)
{
    dep[u]=dep[f]+1;
    fa[u][0]=f;
    for(int i=1;i<=17;i++) fa[u][i]=fa[fa[u][i-1]][i-1];
    rt[u]=modify(rt[f],1,n,s[u]);
    for(int v:g[u])
    {
        if(v==f) continue;
        dfs(v,u);
    }
}

int lca(int x,int y)
{
    if(dep[x]<=dep[y]) swap(x,y);
    for(int i=17;i>=0;i--) if(dep[fa[x][i]]>=dep[y]) x=fa[x][i];
    if(x==y) return x;
    for(int i=17;i>=0;i--)
        if(fa[x][i]!=fa[y][i])
        {
            x=fa[x][i];
            y=fa[y][i];
        }
    return fa[x][0];
}

void solve()
{
    cin>>n>>q;
    tot=0;
    for(int i=1;i<=n;i++) cin>>s[i],g[i].clear(),rt[i]=0;
    for(int i=1;i<n;i++)
    {
        int u,v;
        cin>>u>>v;
        g[u].pb(v);
        g[v].pb(u);
    }   
    dfs(1,0);
    while(q--)
    {
        int x,y,k;
        cin>>x>>y>>k;
        ans.clear();
        int l=lca(x,y);
        query(rt[x],rt[y],rt[l],rt[fa[l][0]],1,n,(dep[x]+dep[y]-2*dep[l]+1)/k+1);
        if(ans.size()==0) cout<<-1<<"\n";
        else
        {
            for(int x:ans) cout<<x<<" ";
            cout<<"\n";
        }
    }
}

signed main()
{
    int T;
    cin>>T;
    while(T--) solve();
    return 0;
}
```
