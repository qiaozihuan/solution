考虑最小生成树的经典性质。

在 MST 内，相同边权的边的条数都是相等的，并且不同边权的边之间是相互独立的。

也就是说我们可以求出一个 MST 后，只考虑**钦定某一边权下的边改变选法**（别的边权的边**不改变**），如果该选法合法，那整个生成树**依然合法**。于是我们只要对每种边权算一个贡献乘起来即可。

考虑如何计算贡献。我们保留其他权值的边，**将连通块看成点**后，就变成了生成树计数了。Matrix-Tree 定理计算即可。

由于要取模，所以要使用辗转相除写法的高斯消元。

```cpp
#include<bits/stdc++.h>
#define N 105
#define M 1005
#define ll long long
#define mod 31011
using namespace std;

struct dsuni{
    int fa[N];
    void init(int n){iota(fa+1,fa+n+1,1);}
    int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
    bool merge(int u,int v)
    {
        u=find(u);
        v=find(v);
        if(u==v) return 0;
        fa[v]=u;
        return 1;
    }
}dsu;
struct mat{
    int n,a[N][N];
    int* operator[](int i){return a[i];}

    void init(int x)
    {
        n=x;
        for(int i=1;i<=n;i++) fill(a[i]+1,a[i]+n+1,0);
    }

    void one(int x)
    {
        init(x);
        for(int i=1;i<=n;i++) a[i][i]=1;
    }

    ll det()
    {
        ll res=1;
        for(int i=1;i<=n;i++)
        {
            for(int j=1;j<=n;j++) (a[i][j]+=mod)%=mod;//,cerr<<a[i][j]<<' ';cerr<<'\n';
        }//cerr<<"---\n";
        auto swp=[&](int x,int y)
        {
            // res=-res;
            for(int i=1;i<=n;i++) swap(a[x][i],a[y][i]);
        };
        for(int k=1;k<=n;k++)
        {
            for(int i=k;i<=n;i++)
            {
                if(!a[i][k]) continue;
                swp(i,k);
                break;
            }
            if(!a[k][k]) return 0;
            for(int i=k+1;i<=n;i++)
            {
                while(a[k][k])
                {
                    if(a[k][k]>a[i][k]) swp(i,k),res=-res;
                    if(!a[k][k]) break;
                    int x=a[i][k]/a[k][k];
                    for(int j=1;j<=n;j++) ((a[i][j]-=a[k][j]*x%mod)+=mod)%=mod;
                    swp(i,k);
                    res=-res;
                }
                swp(i,k);
                res=-res;
            }
        }
        for(int i=1;i<=n;i++) res=res*a[i][i]%mod;
        return (res+mod)%mod;
    }
};
struct edge{
    int u,v,w;
}e[M];
vector<int>vec[M],eid[M];
int n,m,cnt[M];

void kruskal()
{
    sort(e+1,e+m+1,[&](edge x,edge y){return x.w<y.w;});
    for(int i=1;i<=m;i++) vec[e[i].w].push_back(i);
    dsu.init(n);
    int cnt=0;
    for(int i=1;i<=m;i++)
    {
        auto [u,v,w]=e[i];
        u=dsu.find(u);
        v=dsu.find(v);
        if(u==v) continue;
        dsu.merge(u,v);
        ::cnt[w]++;
        eid[w].push_back(i);
        if(++cnt==n-1) break;
    }
    if(cnt<n-1)
    {
        cout<<0;
        exit(0);
    }
}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    vector<int>num;
    for(int i=1;i<=m;i++)
    {
        int u,v,w;
        cin>>u>>v>>w;
        e[i]={u,v,w};
        num.push_back(w);
    }
    sort(num.begin(),num.end());
    num.erase(unique(num.begin(),num.end()),num.end());
    for(int i=1;i<=m;i++) e[i].w=lower_bound(num.begin(),num.end(),e[i].w)-num.begin()+1;
    kruskal();
    ll ans=1;
    for(int i=1;i<=num.size();i++)
    {
        // cerr<<"["<<i<<"]\n";
        dsu.init(n);
        for(int j=1;j<=num.size();j++)
        {
            if(i==j) continue;
            for(auto k:eid[j]) dsu.merge(e[k].u,e[k].v);//,cerr<<e[k].u<<'-'<<e[k].v<<'\n';
        }
        int blk=0;
        unordered_map<int,int>mp;
        for(int j=1;j<=n;j++)
        {
            if(dsu.find(j)^j) continue;
            mp[j]=++blk;
            // cerr<<j<<',';
        }
        mat a;
        a.init(blk-1);
        for(auto j:vec[i])
        {
            auto [u,v,w]=e[j];
            u=dsu.find(u);
            v=dsu.find(v);
            if(u==v) continue;
            // cerr<<u<<'-'<<v<<'\n';
            u=mp[u];
            v=mp[v];
            a[u][u]++;
            a[v][v]++;
            a[u][v]--;
            a[v][u]--;
        }
        // cerr<<'/';
        ans=ans*a.det()%mod;
    }
    cout<<ans;
    return 0;
}
```
