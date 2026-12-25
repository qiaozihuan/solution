注意到我们必须走出形如 $6$ 的路径，其中环的两个接口颜色相同。

考虑枚举这条同色边 $(x,y)$，判断能否走出这条路径。
注意到这等价于判断 $1$ 能否不经过环上点地走到 $x,y$ 之一。

找“不经过某些点”的路径想到点双，因为点双内两点至少有 $2$ 条点不相交路径。

若 $x,y$ 在同一个点双内，$1$ 先走到割点，割点走到 $x\to y$ 的某条路径上，沿着这条路径到 $y$，再沿着另一条路径到 $x$ 即可。

建出圆方树，考虑 $x,y$ 不在同一个点双内的情况。

注意到，如果 $LCA(x,y)$ 距离 $x,y$ 比较远，那么必然被经过多次（如果是方点的话，对应的儿子圆点必然经过多次）。

只有 $y$ 是 $x$ 的祖先或者 $y$ 的父亲方点是 $x$ 的祖先时，才能走出不重复经过点的路径。

建圆方树判一下子树即可，注意图不一定联通，也就是说 $1$ 不一定能到 $x,y$。

```c++
const int N=2e6+5;
vector<int> E[N],T[N];
struct node{
    int u,v;
}se[N];
int n,m,secnt;
string col;

int dfn[N],low[N],dcnt;
int scnt;
int sk[N],tl;
inline void tarjan(int u,int f){
    dfn[u]=low[u]=++dcnt;
    sk[++tl]=u;
    for(auto v:E[u]){
        if(!dfn[v]){
            tarjan(v,u);
            low[u]=min(low[u],low[v]);
            if(low[v]>=dfn[u]){
                ++scnt;
                while(sk[tl+1]!=v){
                    int x=sk[tl];
                    T[scnt].push_back(x);
                    T[x].push_back(scnt);
                    tl--;
                }
                T[scnt].push_back(u);
                T[u].push_back(scnt);
            }
        }else if(v!=f)
            low[u]=min(low[u],dfn[v]);
    }
}

int st[N],ed[N],cct;
int fa[N];
inline void dfstr(int u,int f){
    st[u]=++cct;fa[u]=f;
    for(auto v:T[u]){
        if(v!=f) dfstr(v,u);
    }
    ed[u]=cct;
}
inline bool in(int u,int v){
    if(!u) return 0;
    return st[v]>=st[u] && st[v]<=ed[u];
}

inline void clear(){
    rep(i,1,scnt){
        E[i].clear(),T[i].clear();
        dfn[i]=low[i]=0;
        st[i]=ed[i]=fa[i]=sk[i]=0;
    }
    tl=dcnt=scnt=secnt=cct=0;
}

inline void work(){
    clear();
    read(n),read(m);
    cin>>col;col=" "+col;
    rep(i,1,m) {
        int u,v;read(u),read(v);
        u++,v++;
        if(col[u]==col[v]){
            se[++secnt]={u,v};
        }else{
            E[u].push_back(v),E[v].push_back(u);
        }
    }
    scnt=n;
    rep(i,1,n) if(!dfn[i]) tarjan(i,0);
    rep(i,1,n) if(!st[i]) dfstr(i,0);
    bool fg=0;
    rep(i,1,secnt){
        int u=se[i].u,v=se[i].v;
        if(in(1,u) && in(1,v) && (in(fa[u],v) || in(fa[v],u) || in(u,v) || in(v,u))) fg=1;
    }
    printf(fg?"yes\n":"no\n");
}
```
