圆方树做法。

第二问为 [P3854](https://www.luogu.com.cn/problem/P3854)，考虑删点对其他点连通性的影响，发现在原图上和圆方树上删点是等价的，因此在圆方树上判断点 $C$ 是否在点 $A,B$ 的路径上即可，具体方法是判断 $dis_{A,C}+dis_{C,B}=dis_{A,B}$。

第一问判断边 $(X,Y)$ 是否是 $A,B$ 路径上的割边，体现在圆方树上当且仅当 $X,Y$ 均在 $A,B$ 路径上，且 $X,Y$ 间的方点度数为 $2$，用第一问的方法判断一下即可。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=200100;
const int L=20;
int n,m;
vector<int> a[N],b[N];
int dfn[N],low[N],tot,C,cnt[N];
stack<int> st;
void tarjan(int u,int fa){
    int son=0;
    dfn[u]=low[u]=++tot;
    st.push(u);
    for (auto v : a[u]){
        if (!dfn[v]){
            tarjan(v,u);
            low[u]=min(low[u],low[v]);
            if (low[v]==dfn[u]){
                C++;
                while (st.top()!=v){
                    int t=st.top(); st.pop();
                    b[C].push_back(t);
                    b[t].push_back(C);
                    cnt[t]++,cnt[C]++;
                }
                int t=st.top(); st.pop();
                b[C].push_back(t);
                b[t].push_back(C);
                cnt[t]++,cnt[C]++;
                t=u;
                b[C].push_back(t);
                b[t].push_back(C);
                cnt[t]++,cnt[C]++;
            }
        }
        else low[u]=min(low[u],dfn[v]);
    }
    if (fa==0 and son==0){
        C++;
        b[C].push_back(u);
        b[u].push_back(C);
        cnt[u]++,cnt[C]++;
    }
    return;
}
int dep[N],f[N][L],lg[N];
void dfs(int u,int fa){
    dep[u]=dep[fa]+1;
    f[u][0]=fa;
    for (auto v : b[u]){
        if (v==fa) continue;
        dfs(v,u);
    }
    return;
}
void init(){
    for (int j=1;j<L;j++){
        for (int i=1;i<=n;i++){
            f[i][j]=f[f[i][j-1]][j-1];
        }
    }
    lg[1]=0;
    for (int i=2;i<=n;i++) lg[i]=lg[i/2]+1;
    return;
}
int lca(int u,int v){
    if (dep[u]<dep[v]) swap(u,v);
    while (dep[u]>dep[v]) u=f[u][lg[dep[u]-dep[v]]];
    if (u==v) return u;
    for (int j=L-1;j>=0;j--){
        if (f[u][j]!=f[v][j]){
            u=f[u][j];
            v=f[v][j];
        }
    }
    return f[u][0];
}
int dis(int u,int v){
    int lc=lca(u,v);
    return dep[u]+dep[v]-dep[lc]*2;
}
bool check(int u,int v,int x,int y){
    if (dis(u,x)+dis(x,v)==dis(u,v) and dis(u,y)+dis(y,v)==dis(u,v)){
        if (dep[x]<dep[y]) swap(x,y);
        int t=f[x][0];
        // cerr << x << " " << y << " " << t << " " << cnt[t] << "\n";
        if (cnt[t]==2) return 1;
        else return 0;
    }
    return 0;
}
int main(){
    scanf("%d%d",&n,&m);
    C=n;
    for (int i=1;i<=m;i++){
        int u,v;
        scanf("%d%d",&u,&v);
        a[u].push_back(v);
        a[v].push_back(u);
    }
    for (int i=1;i<=n;i++){
        if (!dfn[i]){
            tarjan(i,0);
            dfs(i,0);
        }
    }
    // for (int i=1;i<=n;i++) cerr << cnt[i] << " \n"[i==n];
    init();
    int q;
    scanf("%d",&q);
    while (q--){
        int op;
        scanf("%d",&op);
        if (op==1){
            int u,v,x,y;
            scanf("%d%d%d%d",&u,&v,&x,&y);
            if (check(u,v,x,y)) puts("no");
            else puts("yes");
        }
        else {
            int u,v,w;
            scanf("%d%d%d",&u,&v,&w);
            if (dis(u,w)+dis(w,v)==dis(u,v)) puts("no");
            else puts("yes");
        }
    }
    return 0;
}
```
:::
