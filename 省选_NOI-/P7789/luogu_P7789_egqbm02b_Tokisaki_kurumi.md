# [题目链接](https://www.luogu.com.cn/problem/P7789)

看到完全图的最小生成树，一般只有两种方法：

1. 优化建图跑 Kruskal。

2. Boruvka 算法。

这道题我们使用优化建图。首先这个 $\min$ 很烦，考虑将 $\min$ 去掉，不难发现，当 $a<b$ 时，$\min({a\bmod b},{b\bmod a})=b\bmod a$。所以我们从小到大排序，发现值相等的数没有用，直接去重即可。接下来枚举倍数 $d$，向 $[d\times x,(d+1) \times x)$ 中的最小值连边，总边数是 $n \ln n$ 级别的，跑一遍 Kruskal 即可。

##### 证明

考虑 $x,y\subseteq [d\times a_i, (d+1)\times a_i),x<y$ 如果我们用 $y$ 而不用 $x$ 扩展联通块，那么一定不优，感性理解一下，假设我们先扩展到 $y$ 再扩展到 $x$ 那么他的贡献一定大于等于先扩展到 $x$ 再扩展到 $y$。

##### code

```cpp
int n;
int p[N];
int ans;
vector<tuple<int,int,int>> v;
struct DSU{
    int fa[N];
    inline void init(int n){
        for(int i=1;i<=n;++i) fa[i]=i;
    }
    inline int find(int x){
        return fa[x]==x?x:fa[x]=find(fa[x]);
    }
    inline void merge(int x,int y){
        x=find(x);y=find(y);
        if(x==y) return;
        fa[x]=y;
    }
}dsu;
inline void solve(){
    read(n);
    for(int i=1;i<=n;++i){
        read(p[i]);
    }
    sort(p+1,p+n+1);
    n=unique(p+1,p+n+1)-p-1;
    for(int i=1;i<=n;++i){
        int l=p[i];
        while(l<=p[n]){
            int r=min(l+p[i],p[n]);
            int pos=lower_bound(p+i+1,p+n+1,l)-p;
            if(p[pos]<=r&&pos<=n){
                v.push_back({i,pos,p[pos]%p[i]});
            }
            l+=p[i];
        }
    }
    dsu.init(n);
    sort(v.begin(),v.end(),[](const tuple<int,int,int>& a,const tuple<int,int,int>& b){
        return get<2>(a)<get<2>(b);
    });
    int cnt=0;
    for(auto [x,y,w]:v){
        if(dsu.find(x)!=dsu.find(y)){
            ++cnt;
            dsu.merge(x,y);
            ans+=w;
            if(cnt==n-1) break;
        }
    }
    write(ans);
}
```
