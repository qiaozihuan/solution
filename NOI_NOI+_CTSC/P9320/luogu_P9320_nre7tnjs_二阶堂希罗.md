提供一种基于分块的 $O (n \sqrt n)$ 做法。~~不会珂朵莉树的看过来~~

首先，我们维护一些数组：

- $a_i$ 代表第 $i$ 个人的位置。

- $val_i$ 代表第 $i$ 个人自己积累的答案。

- $c_i$ 代表第 $i$ 个点目前举办的活动累积了多少评分。

- $al_i$ 布尔值，若为真，说明第 $i$ 块为整块，否则为散块，以下 $pos_i$ 和 $add_i$ 的维护均基于第 $i$ 块是整块。整块定义为一个块，其下属的点均处于同一个位置。

- $pos_i$ 代表第 $i$ 块目前所属的位置。

- $add_i$ 代表第 $i$ 块上积累的答案。

对于 `t` 操作，我们分为散块与整块处理。散块暴力求，整块覆盖，还算好写，注意 $O(1)$ 求 LCA。

接下来对于 `e` 操作，在这里拜谢[EricWan大神的题解中的思路](https://www.luogu.com.cn/article/ah25b6uy)。我们把每一个点的总活动评分统计成 $c_i$，一个人在一个点 $x$ 中待着的时候拿到的活动评分就是走的时候的 $c_x$ 减去刚来的时候的 $c_x$。

于是我们对于每次 `t` 操作，在转移位置 $x$ 到 $y$ 的时候额外加上 $c_x-c_y$，最后拿出答案的时候加上 $c_k$，其中 $k$ 是你求的这个点现在在的位置。

接下来是对于时间复杂度的小小证明：

一开始，我们有 $\frac{n}{B}$ 个散块，每次我们的 `t` 操作至多增加两个散块，每个散块我们需要 $O (\sqrt n)$ 的时间暴力处理。于是对于散块的处理我们就是 $O (n \sqrt n)$ 的。

下附代码：

```cpp
#include<iostream>
#include<cstdio>
#include<cmath>
#include<vector>
#define int long long
using namespace std;
int n,m,q,B,dep[200005],f[200005][25],tot,dfn[200005],faa[200005],nfd[200005],mn[200005][25],a[200005],bl[200005],L[200005],R[200005],add[200005],pos[200005],c[200005],val[200005],lca;
bool al[200005];
vector<int>s[200005];
inline void dfs(int x,int fa){
    dep[x]=dep[fa]+1;dfn[x]=++tot,nfd[tot]=x;faa[x]=fa;
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i];
        if(y==fa) continue;
        dfs(y,x);
    }
}
inline int getlca(int x,int y){
    if(x==y) return x;
    if(dfn[y]<dfn[x]) swap(x,y);
    int len=__lg(dfn[y]-dfn[x]);
    if(dep[mn[dfn[x]+1][len]]<=dep[mn[dfn[y]-(1<<len)+1][len]]) return faa[mn[dfn[x]+1][len]];
    return faa[mn[dfn[y]-(1<<len)+1][len]];
}
inline void pushdown(int x){
    if(!al[x]) return;
    for(int i=L[x];i<=R[x];i++){
        a[i]=pos[x];val[i]+=add[x];
    }
    al[x]=0;pos[x]=0;add[x]=0;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m>>q;B=sqrt(m);
    for(int i=1;i<=m;i++) cin>>a[i];
    for(int i=1;i<n;i++){
        int x,y;cin>>x>>y;
        s[x].push_back(y);
        s[y].push_back(x);
    }
    dfs(1,0);
    dep[0]=1e18;
    for(int i=1;i<=n;i++) f[i][0]=(i+1>n?0:i+1),mn[i][0]=nfd[i];
    for(int i=1;i<=20;i++){
        for(int j=1;j<=n;j++){
            f[j][i]=f[f[j][i-1]][i-1];
            if(dep[mn[j][i-1]]<=dep[mn[f[j][i-1]][i-1]]) mn[j][i]=mn[j][i-1];
            else mn[j][i]=mn[f[j][i-1]][i-1];
        }
    }
    for(int i=1;i<=m;i++){
        bl[i]=(i-1)/B+1;
        if(!L[bl[i]]) L[bl[i]]=i;
        R[bl[i]]=i;
    }
    while(q--){
        char op;int x,y,z;
        cin>>op;
        if(op=='t'){
            cin>>x>>y>>z;
            if(bl[x]==bl[y]){
                pushdown(bl[x]);
                for(int i=x;i<=y;i++){
                    int lca=getlca(a[i],z);
                    val[i]-=dep[a[i]]+dep[z]-2*dep[lca]-(c[a[i]]-c[z]),a[i]=z;
                }
            }else{
                if(x!=L[bl[x]]){
                    pushdown(bl[x]);
                    for(int i=x;i<=R[bl[x]];i++){
                        int lca=getlca(a[i],z);
                        val[i]-=dep[a[i]]+dep[z]-2*dep[lca]-(c[a[i]]-c[z]),a[i]=z;
                    }
                }
                if(y!=R[bl[x]]){
                    pushdown(bl[y]);
                    for(int i=L[bl[y]];i<=y;i++){
                        int lca=getlca(a[i],z);
                        val[i]-=dep[a[i]]+dep[z]-2*dep[lca]-(c[a[i]]-c[z]),a[i]=z;
                    }
                }
                for(int i=bl[x]+(x!=L[bl[x]]);i<=bl[y]-(y!=R[bl[y]]);i++){
                    if(al[i]){
                        int lca=getlca(pos[i],z);
                        add[i]-=dep[pos[i]]+dep[z]-2*dep[lca]-(c[pos[i]]-c[z]);
                        pos[i]=z;
                    }else{
                        for(int j=L[i];j<=R[i];j++){
                            int lca=getlca(a[j],z);
                            val[j]-=dep[a[j]]+dep[z]-2*dep[lca]-(c[a[j]]-c[z]),a[j]=z;
                        }
                        al[i]=1;pos[i]=z;add[i]=0;
                    }
                }

            }
        }else if(op=='e'){
            cin>>x>>y;
            c[x]+=y;
        }else{
            cin>>x;
            // cout<<val[x]<<' '<<bl[x]<<' '<<al[bl[x]]<<' '<<pos[bl[x]]<<' '<<add[bl[x]]<<endl;
            if(al[bl[x]]) cout<<val[x]+add[bl[x]]+c[pos[bl[x]]]<<endl;
            else cout<<val[x]+c[a[x]]<<'\n';
        }
    }
    return 0;
}
```
