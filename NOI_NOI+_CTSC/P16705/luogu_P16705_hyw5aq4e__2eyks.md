有一个暴力做法：

给每个点对 $(u,v)$（满足祖孙关系）连一条权值为 $u\to v$ 简单路径边权异或和的边。询问 $x,y$ 相当于求一条 $x\to y$ 的路径，使得边权最大值最小。

这个是 kruskal 重构树板子，可以做到 $\Theta(n^2\log n+q\log n)$，过不了。

考虑发掘性质，二进制按位考虑：

对于三个点 $x,y,z$ 满足 $x,y$ 均为 $z$ 的不同祖先，令从 $z$ 到 $x$ 的简单路径边权异或和为 $p$，到 $y$ 的为 $q$。

若 $p$ 和 $q$ 的二进制最高位相同，且 $p\geq q$，则 $x\to y$ 的简单路径边权异或和 $<\min(p,q)$，故 $x$ 可以用 $q$ 的代价达到，而不需要 $p$ 的代价。也就是说，$(x,z)$ 这条边不用考虑。

所以，对于一个点 $z$，至多跟 $\log V$ 个祖先连边。这些祖先拥有不同的二进制最高位，且 $z$ 到这个祖先的简单路径边权异或和尽可能小。

可以用 Trie 找到这些祖先，剩余部分与暴力做法相同。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=5e4+5;
int n,fa[N],w[N],Q;
vector<int>e[N];
vector<pii>re[N];
vector<pair<int,pii> >se;
namespace Trie{
    int tag,cnt=1,son[N*20][2],sz[N*20];
    vector<pii>id[N*20];
    void insert(int x,int _id){
        int nw=1;
        sz[1]++;
        ro(i,19,0){
            if (!son[nw][(x>>i)&1])
                son[nw][(x>>i)&1]=++cnt;
            nw=son[nw][(x>>i)&1];
            sz[nw]++;
        }
        id[nw].push_back({x,_id});
    }
    void del(int x){
        int nw=1;
        sz[1]--;
        ro(i,19,0){
            nw=son[nw][(x>>i)&1];
            sz[nw]--;
        }
        id[nw].pop_back();
    }
    void addedge(int u){
        int nw=1;
        ro(i,19,0){
            if (sz[son[nw][(tag>>i)&1^1]]){
                int _nw=son[nw][(tag>>i)&1^1];
                ro(j,i-1,0){
                    if (sz[son[_nw][(tag>>j)&1]])
                        _nw=son[_nw][(tag>>j)&1];
                    else _nw=son[_nw][(tag>>j)&1^1];
                }
                if (!id[_nw].empty()){
                    int v=id[_nw].back().sc;
                    int w=tag^id[_nw].back().fr;
                    se.push_back({w,{u,v}});
                }
            }
            if (sz[son[nw][(tag>>i)&1]])
                nw=son[nw][(tag>>i)&1];
            else break;
        }
        if (!id[nw].empty()){
            int v=id[nw].back().sc;
            se.push_back({0,{u,v}});
        }
    }
}
using namespace Trie;
void dfs(int u){
    tag^=w[u];
    addedge(u);
    insert(tag,u);
    for (auto v:e[u])
        dfs(v);
    del(tag);
    tag^=w[u];
}
namespace Dsu{
    int _fa[N];
    int find(int x){
        if (_fa[x]==x)
            return x;
        return _fa[x]=find(_fa[x]);
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if (x!=y)
            _fa[x]=y;
    }
}
using namespace Dsu;
int dep[N];
void dfs2(int u){
    dep[u]=dep[fa[u]]+1;
    for (auto v:re[u]){
        if (v.fr==fa[u])
            continue;
        fa[v.fr]=u,w[v.fr]=v.sc;
        dfs2(v.fr);
    }
}
namespace lca{
    int f[N][17],fw[N][17];
    void init(){
        fo(i,1,n){
            f[i][0]=fa[i];
            fw[i][0]=w[i];
        }
        fo(j,1,16)
            fo(i,1,n){
                f[i][j]=f[f[i][j-1]][j-1];
                fw[i][j]=max(fw[i][j-1],fw[f[i][j-1]][j-1]);
            }
    }
    int lca(int x,int y){
        if (dep[x]<dep[y])
            swap(x,y);
        ro(j,16,0)
            if (dep[x]-dep[y]>=(1ll<<j))
                x=f[x][j];
        if (x==y)
            return x;
        ro(j,16,0)
            if (f[x][j]!=f[y][j])
                x=f[x][j],y=f[y][j];
        return f[x][0];
    }
}
void init(signed N,vector<signed>P,vector<signed>W){
    n=N;
    fo(i,2,n){
        fa[i]=P[i-1];
        fa[i]++;
        e[fa[i]].push_back(i);
    }
    fo(i,2,n){
        w[i]=W[i-1];
        se.push_back({w[i],{fa[i],i}});
    }
    dfs(1);
    sort(se.begin(),se.end());
    fo(i,1,n)
        _fa[i]=i;
    for (auto i:se){
        int x=i.sc.fr,y=i.sc.sc,w=i.fr;
        if (find(x)!=find(y)){
            re[x].push_back({y,w});
            re[y].push_back({x,w});
            merge(x,y);
        }
    }
    fo(i,1,n)
        fa[i]=w[i]=0;
    dfs2(1);
    lca::init();
}
signed minimum_energy(signed U,signed V){
    int x=U,y=V,z,rs=0;
    x++,y++;
    z=lca::lca(x,y);
    ro(i,16,0)
        if (dep[lca::f[x][i]]>=dep[z]){
            rs=max(rs,lca::fw[x][i]);
            x=lca::f[x][i];
        }
    ro(i,16,0)
        if (dep[lca::f[y][i]]>=dep[z]){
            rs=max(rs,lca::fw[y][i]);
            y=lca::f[y][i];
        }
    return rs;
}
```
