看到 $n-1$ 容易注意到树。注意到无论如何分配这 $m$ 条边生成若干森林，最后形成的森林个数必然不小于 $k$，因为一个森林至多有 $n-1$ 条边。

考虑构造一组森林满足存在点对 $(u,v)$ 在所有 $k$ 个森林中均连通。由于任意分配边都可形成至少 $k$ 个森林，我们每次贪心地将边添加至首个端点不连通的森林即可，这样第 $k$ 个森林中所有连通点对均符合条件，发现没有无解情况。

```cpp
const int N=1e5+5,M=2e5+5;

int n,m;
struct edge{int a,b;}es[M];
struct DSU{
    vec<int> fa;
    void init(){fa.reserve(n+1);rep(i,1,n)fa[i]=i;}
    int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
    void merge(int a,int b){fa[find(a)]=find(b);}
    bool same(int a,int b){return find(a)==find(b);}
}dsu[M];

vec<int> E[M];
vec<int> g[N];

int fa[N],dp[N];
void dfs(int x){
    for(auto y:g[x])if(y!=fa[x])fa[y]=x,dp[y]=dp[x]+1,dfs(y);
}

void INIT(){FASTMOD::INIT(mod);}
void MAIN(){
	#define MultiTasks
    cin>>n>>m;
    int k=(m-1)/(n-1)+1;
    rep(i,1,k)E[i].clear(),dsu[i].init();
    rep(i,1,m)cin>>es[i].a>>es[i].b;
    rep(i,1,m){
        int l=1,r=k;
        while(l<r){
            int m=l+r>>1;
            if(dsu[m].same(es[i].a,es[i].b))l=m+1;
            else r=m;
        }E[l].pub(i),dsu[l].merge(es[i].a,es[i].b);
        if(l==k)break;
    }
    auto [s,t]=es[E[k][0]];
    cout<<s<<" "<<t<<"\n";
    rep(i,1,k){
        rep(i,1,n)g[i].clear(),fa[i]=dp[i]=0;
        for(auto e:E[i])g[es[e].a].pub(es[e].b),g[es[e].b].pub(es[e].a);
        dfs(t);cout<<dp[s]+1<<" ";for(int x=s;x;x=fa[x])cout<<x<<" \n"[x==t];
    }
}
```
