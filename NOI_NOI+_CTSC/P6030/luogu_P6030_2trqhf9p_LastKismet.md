# Sol
可以被称之为模板的图上期望方程。~~但忘记高消干想半小时。~~

无解是简单的，当图上存在节点可以被 $s$ 不经过 $t$ 走到而无法走到 $t$ 则无解。缩点后跑一遍 dfs 即可。

如果是 DAG 那么就是简单期望问题了，逆拓扑序处理即可，期望方程过于基础就不写了。

考虑强连通分量，对于每一个强连通分量，我们都可以列出一个期望方程组，好，高斯消元一下解决了。

具体的，若当前分量有 $n$ 个节点，那么相当于 $n$ 个元，对于每一条连边，若指向的分量已经处理过，当成常数项移到右侧即可，否则指向本分量内部节点，移一下项放到等式左边，把那个 $+1$ 的常数留在右边即可。具体可以参见代码。

tarjan 缩点后点序即为逆拓扑序，所以遍历即可。

关于判无解，只需要从 $s$ 深搜一下即可，具体实现是简单的，可以参见代码。

跑的很快，最慢点 162ms，应该是快读快写和 `vector` 的功劳。

# Code
```cpp
#define poly vec<flt>
poly operator*(poly a,flt b){
    repl(i,0,a.size())a[i]*=b;
    return a;
}
poly operator+(poly a,poly b){
    repl(i,0,a.size())a[i]+=b[i];
    return a;
}
poly operator-(poly a,poly b){
    repl(i,0,a.size())a[i]-=b[i];
    return a;
}

const flt eps=1e-12;

vec<flt> Gauss(int n,vec<poly> mtx){
    int r=1;
    rep(i,1,n){
        int chs=0;
        rep(j,r,n)if(!chs||fabs(mtx[j][i])>fabs(mtx[chs][i]))chs=j;
        if(fabs(mtx[chs][i])<eps)continue;
        swap(mtx[chs],mtx[r]);
        rep(j,1,n)if(j!=r&&fabs(mtx[r][i])>eps)mtx[j]=mtx[j]-mtx[r]*(mtx[j][i]/mtx[r][i]);
        r++;
    }
    vec<flt> res(n+1);
    rep(i,1,n)res[i]=mtx[i][n+1]/mtx[i][i];
    return res;
}

int n,m,s,t;
int u,v;
vec<int> g[N];

int dcnt;
int dfn[N],low[N];
int scnt;
int scc[N];
stack<int> stk;
bool ins[N];
vec<int> SCC[N];
void tarjan(int x){
    dfn[x]=low[x]=++dcnt;
    stk.push(x),ins[x]=1;
    for(auto y:g[x]){
        if(!dfn[y]){
            tarjan(y);
            chmin(low[x],low[y]);
        }else if(ins[y])chmin(low[x],dfn[y]);
    }
    if(low[x]>=dfn[x]){
        ++scnt;
        while(1){
            int tp=stk.top();stk.pop();
            ins[tp]=0;
            scc[tp]=scnt;
            SCC[scnt].pub(tp);
            if(tp==x)break;
        }
    }
}

vec<int> G[N];
bool vis[N];

bool dfs(int x){
    if(vis[x])return 1;
    vis[x]=1;
    if(x==scc[t])return 1;
    if(G[x].empty())return 0;
    for(auto y:G[x])if(!dfs(y))return 0;
    return 1;
}

int rid[N];
flt f[N];

inline void Main(){
    read(n,m,s,t);
    rep(i,1,m){
        read(u,v);
        if(u!=t)g[u].pub(v);
    }
    rep(i,1,n)if(!dfn[i])tarjan(i);
    rep(i,1,n)if(i!=t)for(auto j:g[i])if(scc[i]!=scc[j])G[scc[i]].pub(scc[j]);
    if(!dfs(scc[s]))return put("INF");
    rep(i,1,scnt){
        if(!vis[i]||i==scc[t])continue;
        int n=SCC[i].size();
        vec<poly> mtx(n+1,poly(n+2,0));
        repl(j,0,n)rid[SCC[i][j]]=j+1,mtx[j+1][j+1]=1;
        for(auto x:SCC[i])for(auto y:g[x]){
            if(scc[x]==scc[y])mtx[rid[x]][rid[y]]-=1.0/g[x].size(),mtx[rid[x]][n+1]+=1.0/g[x].size();
            else mtx[rid[x]][n+1]+=(f[y]+1)/g[x].size();
        }
        auto res=Gauss(n,mtx);
        for(auto x:SCC[i])f[x]=res[rid[x]];
    }
    put(f[s]);
}
```
