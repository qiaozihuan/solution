首先树上最远距离是直径，这启发我们从直径上想。首先我们按照 kruskal 的想法，先将所有直径选上，而之后我们知道结论距离一点距离最长的边一定是直径，那么我们对于不是直径端点的点连到一个直径端点上一定最优，则设 $\operatorname{far}(i)$ 为距离 $i$ 最远的点的距离，$D$ 为直径长度，转为求：

$$
\sum_{i=1}^n \operatorname{far}(i)-D
$$

然后直径还有一个性质是所有直径交于一个中点（可能是边），然后所有点与一个直径端点的路径也交于这个点。则我们可以先将一条边拆为两条边，中间建一个虚点。那么就避免了这个中点在边上，而之后我们只需要将答案除以 $2$ 即可，维护中点 $O$ 和所有点到中点距离之和和直径，相当于求：

$$
\sum_{i=1}^n \operatorname{dis}(i,O)+\frac{nD}{2}-D
$$

对于直径，我们考虑加入一个新点如果变化，则新直径的一个端点是这个新节点，另一个一定是原直径的一点，那么假设原直径两端点是 $p,q$，新加点是 $u$，则新直径只需要在 $\operatorname{dis}(p,q),\operatorname{dis}(u,p),\operatorname{dis}(u,q)$ 中取最大即可。那么如果边长，则说明 $u$ 原本在树上接的点到原直径一端也是直径，则原直径中点重合，那么我们知道了直径中点最多一次操作也只会延一条原树边移动。

那么如果 $O$ 向下，假设 $x\to y$，那么子树 $y$ 的所有点距离减一，子树外加一，有：

$$
\Delta=(N-\operatorname{sz}_y)-\operatorname{sz}_y=N-2\operatorname{sz}_y
$$

其中 $N$ 指现在树的节点个数。那么向上 $y\to x$ 就同理

$$
\Delta=\operatorname{sz}_y-(N-\operatorname{sz}_y)=2 \operatorname{sz}_y-N
$$

那么还是套路地离线下来直接树状数组统计子树和即可。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
using namespace std;
typedef long long ll;
const int MAXN=8e5+5;
int n,Q;
vector<int>adj[MAXN];
int fa[MAXN][20],dep[MAXN],dfn[MAXN],dfntot,sz[MAXN];
void dfs(int u,int f){
    fa[u][0]=f;
    dfn[u]=++dfntot;
    sz[u]=1;
    rep(i,1,19){
        fa[u][i]=fa[fa[u][i-1]][i-1];
    }
    dep[u]=dep[f]+1;
    for(auto v:adj[u]){
        if(v==f){
            continue;
        }
        dfs(v,u);
        sz[u]+=sz[v];
    }
}
int lca(int u,int v){
    if(dep[u]>dep[v]){
        swap(u,v);
    }
    int del=dep[v]-dep[u];
    for(int i=0;del;i++){
        if(del&1){
            v=fa[v][i];
        }
        del>>=1;
    }
    if(u==v){
        return u;
    }
    for(int i=19;i>=0;--i){
        if(fa[u][i]!=fa[v][i]){
            u=fa[u][i],v=fa[v][i];
        }
    }
    return fa[u][0];
}
int dis(int u,int v){
    return dep[u]+dep[v]-2*dep[lca(u,v)];
}
int jmp(int u,int p){
    for(int i=0;p;++i){
        if(p&1){
            u=fa[u][i];
        }
        p>>=1;
    }
    return u;
}
int ml(int u,int v){
    if(dep[u]>dep[v]){
        swap(u,v);
    }
    return jmp(v,dis(u,v)/2);
}
int t[MAXN],tot;
int lb(int x){
    return x&-x;
}
void add(int x){
    while(x<=tot){
        t[x]++;
        x+=lb(x);
    }
}
int qry(int x){
    int ans=0;
    while(x){
        ans+=t[x];
        x-=lb(x);
    }
    return ans;
}
int query(int u){
    return qry(dfn[u]+sz[u]-1)-qry(dfn[u]-1);
}
int q[MAXN];
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>Q;
    tot=n+Q;
    rep(i,1,n-1){
        int u,v;
        cin>>u>>v;
        tot++;
        adj[u].push_back(tot);
        adj[v].push_back(tot);
        adj[tot].push_back(u);
        adj[tot].push_back(v);
    }
    rep(i,1,Q){
        cin>>q[i];
        ++tot;
        adj[q[i]].push_back(tot);
        adj[n+i].push_back(tot);
        adj[tot].push_back(q[i]);
        adj[tot].push_back(n+i);
    }
    dfs(1,0);
    int l=0,r=0;
    rep(i,1,n){
        if(l==0||dep[l]<dep[i]){
            l=i;
        }
    }
    dfntot=0;
    dfs(l,0);
    rep(i,1,n){
        if(r==0||dep[r]<dep[i]){
            r=i;
        }
    }
    int o=ml(l,r),D=dis(l,r);
    ll ans=0;
    rep(i,1,n){
        ans+=dis(i,o);
        add(dfn[i]);
    }
    cout<<(ans+1ll*n*D/2-D)/2<<"\n";
    rep(i,1,Q){
        int dx=dis(n+i,l),dy=dis(n+i,r);
        ans+=dis(n+i,o);
        add(dfn[n+i]);
        if(dx<dy){
            swap(dx,dy);
            swap(l,r);
        }
        int no=o;
        if(dx>D){
            D=dx;
            r=n+i;
            no=ml(l,r);
        }
        if(no!=o){
            if(no==fa[o][0]){
                ans+=2*query(o)-(n+i);
            }else{
                ans+=(n+i)-2*query(no);
            }
            o=no;
        }
        cout<<(ans+1ll*(n+i)*D/2-D)/2<<"\n";
    }
    return 0;
}
```

::::
