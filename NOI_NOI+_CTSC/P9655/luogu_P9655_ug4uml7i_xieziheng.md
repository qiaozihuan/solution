好题。这道题其实不难，可惜赛时没做出来。

首先注意到到对于以点 $x$ 为根的点集的最大值为 $x$ 和其子树中所有能和其拼接成合法括号序列的连通块的大小。所以可以暴力枚举每个点，搜它的子树，找到所有满足条件的点，算一下连通块大小，再取 $\max$，可以得到 $25$ 分。

考虑一个序列的括号匹配：从左向右扫，遇到左括号加到栈里，遇到右括号和栈顶匹配并弹栈。

类似的，在这里，搜的时候可以遇到左括号塞进栈里，右括号匹配弹栈。然后在一个点搜完后为了消除它对它兄弟的影响，所以如果是左括号就弹掉，如果是右括号且匹配上了再插回去。

于是可以得到每个节点向上匹配到的祖先。然后考虑每个节点所在的最大集合的大小：初始只包含自己，然后和祖先匹配，将路径上的所有点加入集合，并和祖先上的点合并。但是这样会有一点问题，就是 $()()$ 这样的括号序列中间不会合并。考虑括号序列的结构：$(A)$ 或 $AB$，对于第一种是不需要处理的，这是由于两端的匹配括号已经覆盖了全部路径，但是第二种情况需要处理。记 $f_x$ 为 $x$ 匹配上的点。则如果 $f_x$ 的父亲也可以继续向上匹配，说明这是一个 $AB$ 型的括号序列，于是把 $f_x$ 合并到 $f_x$ 的父亲上。合并可以启发式合并。

然后是快速计算树上连通块的大小。直接给出结论：按照 dfs 序从小到大排，则大小为 $\frac {\sum_{\operatorname{cyc}} {\operatorname{dis}(a_i,a_{i+1})}} 2 +1$，这是个经典结论，可以参见 $P3320$ 和 $CF372D$。

时间复杂度线性对数。

代码：

```cpp
#include <bits/stdc++.h>
#define il inline
using namespace std;
const int N=5e5+5;
int n,fa[N][20],de[N],lg[N],dfn[N],cnt,st[N],top,to[N],ans;char s[N];
vector<int> e[N],g[N];
il void add(int x,int y){e[x].push_back(y);}
int f[N],siz[N];
int find(int x){return x==f[x]?x:f[x]=find(f[x]);}
il void Union(int x,int y){
    x=find(x),y=find(y);
    if(x==y) return ;
    if(siz[x]<siz[y]) swap(x,y);
    f[y]=x,siz[x]+=siz[y];
    for(int u:g[y]) g[x].push_back(u);
}
void dfs(int x,int fath){
    if(s[x]=='(') st[++top]=x;
    else{
        if(!top) to[x]=-1;
        else to[x]=st[top--];
    }
    fa[x][0]=fath,de[x]=de[fath]+1,dfn[x]=++cnt;
    for(int i=1;i<=19;++i) fa[x][i]=fa[fa[x][i-1]][i-1];
    for(int y:e[x]) if(y!=fath) dfs(y,x);
    if(s[x]=='(') --top;
    else if(to[x]>0) st[++top]=to[x];
}
il int lca(int x,int y){
    if(de[x]<de[y]) swap(x,y);
    while(de[x]>de[y]) x=fa[x][lg[de[x]-de[y]]];
    if(x==y) return x;
    for(int i=19;i>=0;--i) if(fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
    return fa[x][0];
}
il int dis(int x,int y){return de[x]+de[y]-2*de[lca(x,y)];}
void dfs1(int x,int fath){
    for(int y:e[x]) if(y!=fath) dfs1(y,x);
    int y=to[x];if(y<=0) return ;
    Union(y,x);
    if(to[fa[y][0]]>0) Union(fa[y][0],y);
}
int x,y,cur;
int main(){
    //freopen("P9655_8.in","r",stdin);
    scanf("%d%s",&n,s+1);
    for(int i=2;i<=n;++i) scanf("%d%d",&x,&y),add(x,y),add(y,x),lg[i]=lg[i>>1]+1;
    for(int i=1;i<=n;++i) f[i]=i,siz[i]=1,g[i].push_back(i);
    dfs(1,0),dfs1(1,0);
    for(int i=1;i<=n;++i){
        if(find(i)!=i) continue;
        sort(g[i].begin(),g[i].end(),[](int x,int y){return dfn[x]<dfn[y];});
        cur=0;
        for(int j=1;j<g[i].size();++j) cur+=dis(g[i][j-1],g[i][j]);
        cur+=dis(*(--g[i].end()),g[i][0]),ans=max(ans,cur/2+1);
    }
    if(ans==1) ans=0;
    printf("%d",ans);
    return 0;
}
```
