## 前言

不玩星白的注定只能度过后面忘了。

## Solution

考虑贪心地想，从 $s$ 出发时，我们可以在编号不超过 $s$ 的连通块里随便走，这不会增加答案。

如果要打破当前这个 $s$ 的限制，我们就需要走到一个**与当前连通块直接连接**的编号更大的点上。

显然，我们一定会走到编号最大的那个点。

---

当前可能已经打破了若干次限制，若我们已经可以在编号不超过 $s'$ 的连通块里随便走，那么只有当 $t$ 被包含在这个连通块里时，我们才能直接走到终点。

我们注意到每个问题的形态比较统一：

- 给定 $s$，求与 $s$ 所在的所有点编号都不超过 $s$ 的连通块**直接相连**的点中编号最大的点。

我们定义 $b_x$ 表示与 $x$ 直接相连的点中编号最大的那一个，则我们不难注意到上面的问题转化成了在 Kruskal 重构树上的子树 $\max$。

---

问题就是求跳多少次会跳到重构树上 $t$ 的祖先的位置。

直接倍增维护即可。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

int n,m,q;
vector<int> g[200010],h[200010];
int d[200010][18];

int ufa[200010],val[200010];
static inline int ufind(int x){while(x!=ufa[x]) x=ufa[x]=ufa[ufa[x]];return x;}
static inline bool umerge(int x,int y){
    x=ufind(x),y=ufind(y);
    if(x==y) return false;
    return ufa[x]=y,val[y]=max(val[y],val[x]),true;
}

#define Min(x,y) (dfn[x]<dfn[y]?x:y)
int dfn[200010],st[18][200010],dfn_cnt;
void dfs(int x,int p=0){
    st[0][dfn[x]=++dfn_cnt]=p;
    for(int y:h[x]) dfs(y,x);
}

void dfn_init(){
    for(int j=1;(1<<j)<=n;j++) for(int i=1;i+(1<<j)-1<=n;i++) st[j][i]=Min(st[j-1][i],st[j-1][i+(1<<(j-1))]);
}

int getlca(int x,int y){
    if(x==y) return x;
    if((x=dfn[x])>(y=dfn[y])) swap(x,y);
    int plen=__lg(y-x);
    return Min(st[plen][x+1],st[plen][y-(1<<plen)+1]);
}
#undef Min

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>q;
    for(int i=1;i<=m;i++){
        int x,y;cin>>x>>y;
        g[x].push_back(y),g[y].push_back(x);
    }

    for(int i=1;i<=n;i++){
        ufa[i]=val[i]=i;
        for(int y:g[i]) val[i]=max(val[i],y);
    }

    for(int x=1;x<=n;x++) for(int y:g[x]) if(y<x){
        y=ufind(y);
        if(umerge(y,x)) h[x].push_back(y);
    }
    dfs(n),dfn_init();

    for(int i=1;i<=n;i++) d[i][0]=val[i];
    for(int j=1;j<18;j++) for(int i=1;i<=n;i++) d[i][j]=d[d[i][j-1]][j-1];

    while(q--){
        int x,y;cin>>x>>y;

        int ans=2;
        if(getlca(x,y)==x) ans=1;
        else for(int i=17;i>=0;i--){
            int v=d[x][i];
            if(getlca(v,y)!=v) x=v,ans+=(1<<i);
        }
        cout<<ans<<"\n";
    }

    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
