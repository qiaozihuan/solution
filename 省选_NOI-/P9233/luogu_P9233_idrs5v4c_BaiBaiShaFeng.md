## 题意

> 给你一颗节点数为 $n$ 的树，每个点有一个颜色，询问有多少节点满足它子树中各个颜色节点数相等。

我们还需要 $O(n\log n)$ 左右的算法。

## 分析

询问子树上的统计问题，我们可以使用树上启发式合并，这个题还是很套路的。

如何快速判断各个颜色数相等？我们记录一下总共出现的颜色数和每个节点数的颜色数量就行，这两个在树上启发式合并过程中维护就行，很简单，最后询问的时候我们利用所询问节点的颜色判断即可。

算是板子，具体实现看一下代码便懂了。

## 代码


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MN=5e5+515;
struct Node{
    int nxt, to;
}node[MN];
int head[MN], tottt;
inline void insert(int u, int v){
    node[++tottt].to=v;
    node[tottt].nxt=head[u];
    head[u]=tottt;
    return;
}
int cntid[MN];//统计节点数量为i的颜色个数
int col[MN], tmp[MN];//存颜色的
int cntcol[MN], totcol;//统计一共有多少种颜色
void Add(int c){
    if(cntcol[c]==0) totcol++;
    cntcol[c]++;
    cntid[cntcol[c]-1]--;
    cntid[cntcol[c]]++;
}
void Del(int c){
    if(cntcol[c]==1) totcol--;
    cntcol[c]--;
    cntid[cntcol[c]+1]--;
    cntid[cntcol[c]]++;    
}
int Getsub(int u){
    int c=tmp[u];
    if(totcol==cntid[cntcol[c]]) return true;
    return false;
}
int depth[MN], fa[MN], siz[MN], son[MN], l[MN], r[MN];
int dfn_cnt;
void dfs1(int u, int father){
    fa[u]=father; depth[father]=depth[u]-1; siz[u]=1;
    l[u]=++dfn_cnt; col[dfn_cnt]=tmp[u];
    for(int i=head[u];i;i=node[i].nxt){
        int v=node[i].to;
        if(v==father) continue;
        dfs1(v,u);
        siz[u]+=siz[v];
        if(siz[son[u]]<siz[v]) son[u]=v;
    }
    r[u]=dfn_cnt;
}
int ans=0;
void dfs(int u, int father, bool keep){
    for(int i=head[u];i;i=node[i].nxt){
        int v=node[i].to;
        if(v==father||v==son[u]) continue;
        dfs(v,u,false);
    }
    if(son[u]) dfs(son[u],u,true);
    for(int i=head[u];i;i=node[i].nxt){
        int v=node[i].to;
        if(v==son[u]||v==father) continue;
        for(int j=l[v]; j<=r[v]; ++j){
            Add(col[j]);
        }
    }
    Add(tmp[u]);
    ans+=Getsub(u);
    if(!keep){
        for(int i=l[u]; i<=r[u]; ++i) Del(col[i]);
    }
}
int n;
signed main(){
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0); cin>>n;
    for(int i=1,c,father; i<=n; ++i){
        cin>>c>>father; tmp[i]=c;
        if(father) insert(i,father),insert(father,i);
    }
    dfs1(1,1);
    dfs(1,1,false);
    cout<<ans<<'\n';
    return 0;
}
```
