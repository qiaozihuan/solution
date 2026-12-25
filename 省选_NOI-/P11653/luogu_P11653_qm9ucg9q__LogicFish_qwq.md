好想 rua 小猫啊……
## 思路
在题目里，无向图组成的是树，而且是基环树（有自环的测试点相当于把基环树里“环”上的“非树边”去掉了）。做基环树的问题当然有个很模板的做法，那就是“依次决定‘非树边’的三种状态”，即“不走这条边”，和“两种不同方向通过这条边”，总共三种选择。  
但是我们还是不知道这题该怎么做……  
### 简单一些的问题
此题有一个思路相近的版本：[Canal Crossing](https://www.luogu.com.cn/problem/P15209)。  
这两题都是**给出类似树形的图结构，求出另外一些边必需经过时，最短的欧拉回路**。  
但是两题有什么区别呢？  
::cute-table{tuack}
|不同方面|本题|简单版（Canal Crossing）|
|:-:|:-:|:-:|
|树形结构|**基环树**，有一条边破坏了树的结构|标准的、连通的树|
|必需经过的那些边|**有向的**|无向的|
|最终欧拉回路的结果|**入度必须等于出度**|每个点度数是偶数即可|

两题的关键点都在于，从叶子往上搜索的时候，子节点的度数**只能被和父节点相连的那 $\bm{1}$ 条边更改**。因此，在 Canal Crossing 中，通过子树内度数和的奇偶性就能判断要不要跑到父节点上去。  
这样的方法能不能用在这题呢？**当然可以！**  
### 这题的解法
有向图，如果能用在欧拉回路里，那么入度必须等于出度。如果让点 $i$ 的出度 $outdeg_{i}$ 是正数、入度 $indeg_{i}$ 是负数，那么 $indeg_{i}+outdeg_{i}=0$。  
同时，无论用什么样的方式，连接子节点 $x$ 和父节点 $pre$ 的那条边，只有 $x\rarr pre$，$pre\rarr x$ 和不走，这三种情况，这些情况对节点 $x,pre$ 的出度入度都会产生改变。我们要做的，就是让树上的无向边，来平衡有向边的度数差！  
所以，引入 $deg_{x},sumdeg_{x}$，分别表示 $x$ 的度数（出 $+1$，入 $-1$），和 $x$ 子树内度数和。这样，我们就能用一个数组，求出 $x$ 子树内我们需要的全部信息啦！  
接下来就是判断啦，假如我们已经求出了 $x$ 子树的度数和这些东西啦。接下来，对于 $sumdeg_{x}$：
1. 如果 $|sumdeg_{x}|\gt1$：这个时候出入度的差超过了 $1$，但是我们的边 $x\lrarr pre$ 只能让 $x$ 度数改变 $1$，所以此时一定无解了。
2. 如果 $|sumdeg_{x}|=1$：这个时候，利用边 $x\lrarr pre$ 能平衡 $x$ 的度数。把这条边的方向定下来，然后继续搜索就可以啦。
3. 如果 $|sumdeg_{x}|=0$：不用考虑 $x\lrarr pre$ 这条边，毕竟图内本来就连通了。

不过，判断 $2,3$ 可能存在的问题，是“图虽然连通，但是由于有向边的问题，所以并不能到达所有的点”。这里用并查集来维护连通性（合并时始终按照**每条边实际的走向**，形成了欧拉回路时所有点会汇聚到同一个节点，于是在并查集里也就成了一整块连通块）。因此，如果此时不能得到连通的情况，说明我们找了个“假”欧拉回路……  
然后这题也就差不多做完啦\~！  

### 具体的实现
我们在最开头，写出了“分类讨论非树边经过方向（或者不经过）”的框架，但是怎么确定这条边的这个方向**一定被经过**了？  
一个暴力但是简单的思路：把这条边的这个方向，存储到**必须经过的有向边集合**里，然后这条边就一定能被经过了！  
不过我们要保存初始的图，不要忘记了！
## 代码
### 复杂度分析
::cute-table{tuack}
|代码任务|时间复杂度|备注|
|:-:|:-:|:-|
|输入|$\operatorname{O}(n+m)$|这个就不用说明了吧……|
|保存原图|$\operatorname{O}(n+m)$|包括每条边、每个点的度数。|
|搜索|$\operatorname{O}(n)$|有 $n$ 个点要搜索，并查集的复杂度可以忽略不计。|
|判断“连通块”是否真的能用有向边连通|$\operatorname{O}(n)$|最多 $n$ 个点要连到一起。|
### Talk is cheap, show me the code!
:::success[AC Code]
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
#include<vector>
#define int long long
#define rep(v, s, e) for(int v=(s);v<=(e);v++)
#define dec(v, e, s) for(int v=(e);v>=(s);v--)
const int MAXN = 2e4, INF = (int)(1e18)+987;
struct DSU{//并查集封装
    int fa[MAXN + 5];
    inline void Reset();
    inline int Findfa(int x);
    inline bool isConnected(int x, int y);
    inline void Merge(int x, int y);
};
int n, m, ans;
DSU dsu;
int linkx, linky;
std::vector<int>graph[MAXN + 5];//基环树
std::vector<int>graph_cpy[MAXN + 5];//dir_graph 的副本
std::vector<int>dir_graph[MAXN + 5];//有向边
int deg[MAXN + 5], deg_cpy[MAXN + 5], sumd[MAXN + 5];//度数、副本、度数和
inline void ResetGraph();
inline void UpdAns();
inline bool DFS(int x, int pre,int &sum);//返回值代表是否有解，sum代表“加入的树边的数量”
void Init(), PreSolve(), Input(), Solve(), Answer(), AC();
signed main(){
    AC();
    return 0;
}
void Init(){
    std::ios::sync_with_stdio(false),
    std::cin.tie(0),std::cout.tie(0);
    #ifndef ONLINE_JUDGE
    std::freopen("FILE.in" , "r", stdin );
    std::freopen("FILE.out", "w", stdout);
    #endif
}
void AC(){
    Init();
    int T = 1;
    //std::cin >> T;
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){
    n = MAXN, ans = INF;
    dsu.Reset();
}
void Input(){
    std::cin >> n >> m;
    int x, y;
    rep(i, 1, n){
        std::cin >> x >> y;
        if(dsu.isConnected(x, y))
            linkx = x, linky = y;//找非树边
        else
            dsu.Merge(x, y),
            graph[x].push_back(y),
            graph[y].push_back(x);
    }
    rep(i, 1, m){
        std::cin >> x >> y;
        dir_graph[x].push_back(y);
        deg[x]++, deg[y]--;
    }
}
void Solve(){
    //ans 记得取最小值。
    //not go lx <-> ly
    rep(i, 1, n) graph_cpy[i] = dir_graph[i], deg_cpy[i] = deg[i];
    ResetGraph();
    UpdAns();
    if(linkx == linky) return;//非树边其实是自环，没有这条边。
    m++;
    //lx -> ly
    ResetGraph();
    dir_graph[linkx].push_back(linky), deg[linkx]++, deg[linky]--;
    UpdAns();
    //ly -> lx
    ResetGraph();
    dir_graph[linky].push_back(linkx), deg[linky]++, deg[linkx]--;
    UpdAns();
}
void Answer(){
    std::cout << (ans == INF ? -1 : ans);
}
inline void DSU::Reset(){
    rep(i, 1, n) fa[i] = i;
}
inline int DSU::Findfa(int x){
    return fa[x] == x ? x : fa[x] = Findfa(fa[x]);
}
inline bool DSU::isConnected(int x, int y){
    return Findfa(x) == Findfa(y);
}
inline void DSU::Merge(int x, int y){
    x = Findfa(x), y = Findfa(y);
    if(x == y) return;
    fa[x] = y;
}
inline void ResetGraph(){
    dsu.Reset();
    rep(i, 1, n) deg[i] = deg_cpy[i];
    rep(i, 1, n) dir_graph[i] = graph_cpy[i];
    rep(i, 1, n) sumd[i] = 0;
}
inline void UpdAns(){
    int res = 0;
    if(!DFS(1, 0, res)) return;
    rep(i, 1, n) deg[i] = 0;
    rep(x, 1, n) for(int y: dir_graph[x]) deg[y]++;
    rep(i, 1, n) if(deg[i] != dir_graph[i].size()) return;//入度是否等于出度？
    int rt = 0;
    rep(i, 1, n) if(dsu.Findfa(i) != i){
        if(!rt || dsu.Findfa(i) == rt) rt = dsu.Findfa(i);
        else return;
    }//这n个点是不是都连通了？
    ans = std::min(ans, m + res);
}
inline bool DFS(int x, int pre, int &sum){
    sumd[x] = deg[x];
    for(int y: graph[x]){
        if(y == pre) continue;
        if(!DFS(y, x, sum)) return false;
        sumd[x] += sumd[y];
    }
    for(int y: graph_cpy[x]) dsu.Merge(y, x);//y -> x
    if(std::abs(sumd[x]) > 1) return false;
    if(sumd[x] > 0)//x 少一个入边才能平衡
        dir_graph[pre].push_back(x), dsu.Merge(pre, x), sum++;
    else if(sumd[x] < 0)//x 少一个出边才能平衡
        dir_graph[x].push_back(pre), dsu.Merge(x, pre), sum++;
    return true;
}
```
:::
### 注意事项
我们跑了三次算法更新答案，所以一定要**重置图**！
:::info[闲话]
之前那篇因为全是喵字被 ban 掉了，我再也不敢了喵……
:::
