> 还得是 OIFC。

我将简述做题思路。

### Hint 1：这是边双。

看题得知。主要是别看成有向边。

### Hint 2：正难则反。

你发现大部分图论相关的玩意都特别能加边，删边一般来说要比加边困难。本题没强制在线，所以离线下来倒着做。

### Hint 3：dfs 生成树覆盖求桥法

~~因为我不会Tarjan~~ 容易想到一种特别好写的求桥的方法，就是你先做一棵 dfs 生成树，然后用非树边做覆盖。为了保证复杂度，考虑差分，最后非树边显然都不是桥，树边是桥当且仅当该树边连接的儿子的子树内差分数组和为 $0$。（具体流程也可以看 [双连通分量-OI Wiki](https://oi.wiki/graph/bcc/#%E5%B7%AE%E5%88%86%E7%AE%97%E6%B3%95) ）

虽然这题你要是每次加边和查询都线性就寄了，但是你发现了覆盖边直接判这个性质。

于是你想到一个特别好做法：树剖，剖完了直接用非树边盖树边。这样做复杂度是 $O(n\log^2 n)$，足以通过本题。

不过这个地方有一些值得注意的，就是 **当加的边连接的两个点本来不连通时该怎么做**。显然这时候你要是盖边你没的盖，你也不能贸然往树里插，因为 $dfn$ 会乱成一团。

于是分化出了两个流派：

1. 合并时换根+合并，坚持剖下去
2. 想更牛的做法

下面讲更厉害的做法。

根据边双的传递性，容易想到用并查集维护。但是你发现你好像直接维护比较困难。

### Hint 4：没人告诉你不能用辅助数组维护边双性质

你考虑建立一个数组 $cnt_i$，表示在树上 $i$ 和 $fa_i$ 这条边被盖了 $0/1/>2$ 次。当 $cnt_i$ 达到 $2$ 时，合并 $i$ 和 $fa_i$。

然后你考虑怎么保证每次都先加入树边再加入非树边（否则如果有两条非树边先被加入且都盖住了一条没加入的树边那你就假飞了）。

### Hint 5：特殊的最小生成树！

考虑把边按照丢弃时间戳降序排。

这样如果非树边加入了，它连的两个点必然早就连通了，不然它自己就成树边了。

于是你获得了最终做法：建立时间最小生成树 -> 加边时向上跳边双连通块，查询时在边双连通并查集内查询连通性。

总复杂度比较逆天。

如果你最小生成树是排序做的，那这一部分复杂度是 $O(n\log n)$。但是你发现完全可以每次删边时直接往后插，那你用 `vector` 实现最劣复杂度是跑得飞快（常数在千分之一级别）的 $O(n^2)$（此处假设出题人卡你）；用链表实现复杂度是 $O(n)$。

关于你的并查集，首先整棵树每条边至多被跳 $2$ 次，合并 $1$ 次。

所以如果你为了方便写的是路径压缩+向上合并（方便找跳到的节点编号），那你复杂度是 $O(n\log n)$。如果你乐意写路径压缩+按秩合并，复杂度就是 $O(n\ \alpha(n))$。

但是还有厉害的科技，也就是 **树分块**，可以参考 [RMQ标准算法和线性树上并查集](https://ljt12138.blog.uoj.ac/blog/4874)。可以做到 $O(n)$。

因此如果你非常能写，复杂度可以做到理论线性。

~~但是我很不能写~~ 以下给出排序最小生成树+路径压缩向上合并的 $O(n\log n)$ 代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
const long long N=1e5+5;
struct edge{int u,v,ord,appe;};
struct work{int x,y;bool ans;char opt;};
int n,m,q,x,y,fa[N],cnt[N],dep[N],trfa[N];
edge e[N];
work init;
vector<int> ch[N];
vector<work> mem;
unordered_map<long long,int> mp;//处理删边标记
inline bool cmp1(edge a,edge b){return a.appe<b.appe;}
inline bool cmp2(edge a,edge b){return a.ord<b.ord;}
int find(int p){return(p==fa[p])?(p):(fa[p]=find(fa[p]));}
inline void reset(){for(int i(1);i<=n;++i) fa[i]=i;}
void dfs(int p,int fa){
    trfa[p]=fa,dep[p]=dep[fa]+1;
    for(int i(0);i<ch[p].size();++i) if(ch[p][i]!=fa) dfs(ch[p][i],p);
}
inline void merge(int u,int v){
    if(find(u)==find(v)) return;
    u=find(u),v=find(v);
    while(find(v)!=find(u)){
        if(dep[find(u)]>dep[find(v)]) swap(u,v);
        if(!cnt[v]) ++cnt[v];
        else fa[v]=find(trfa[v]);
        v=find(trfa[v]);
    }
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> m >> q;
    for(int i(1);i<=m;++i) cin >> e[i].u >> e[i].v,e[i].appe=0,e[i].ord=i,mp[e[i].u*N+e[i].v]=mp[e[i].v*N+e[i].u]=i;
    while(q--){
        cin >> init.opt;
        if(init.opt=='Z') cin >> x >> y,init.x=mp[x*N+y],e[init.x].appe=q+1,mem.push_back(init);
        else cin >> init.x >> init.y,mem.push_back(init);
    }
    sort(e+1,e+m+1,cmp1),reset();//一定记得排回去！！！
    for(int i(1),u,v;i<=m;++i){
        u=e[i].u,v=e[i].v;
        if(find(u)!=find(v)) ch[u].push_back(v),ch[v].push_back(u),fa[find(u)]=find(v);
    }
    for(int i(1);i<=n;++i) if(!trfa[i]) dep[i]=1,dfs(i,0);
    sort(e+1,e+m+1,cmp2),reset();
    for(int i(1);i<=m;++i){
        if(dep[e[i].u]>dep[e[i].v]) swap(e[i].u,e[i].v);
        if(!e[i].appe) merge(e[i].u,e[i].v);
    }
    for(int i(mem.size()-1),u,v;~i;--i){
        if(mem[i].opt=='Z') merge(e[mem[i].x].u,e[mem[i].x].v);
        else mem[i].ans=(find(mem[i].x)==find(mem[i].y));
    }
    for(int i(0);i<mem.size();++i) if(mem[i].opt=='P'){
        if(mem[i].ans) cout << "TAK\n";
        else cout << "NIE\n";
    }
    return 0;
}
```
