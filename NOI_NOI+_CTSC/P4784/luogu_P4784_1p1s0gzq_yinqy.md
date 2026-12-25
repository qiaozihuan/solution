### 相关题目

[P6192 【模板】最小斯坦纳树](https://www.luogu.com.cn/problem/P6192)

[P4294 [WC2008] 游览计划](https://www.luogu.com.cn/problem/P4294)

------

### 题意解释

说人话环节：给定一个无向图，求把 $k$ 个节点联通的最小代价（$k \leq 5$）。

这就是最小斯坦纳树（最小树的一般版），给定连通图 $G$ 中的 $n$ 个点与 $k$ 个关键点，连接 $k$ 个关键点，使得生成树的所有边的权值和最小。

### 思路

结合 [斯坦纳树 - OI Wiki](https://oi-wiki.org/graph/steiner-tree/) 中的知识，我们可以知道直接连接这 $k$ 个关键点生成的权值和不一定是最小的，或者这 $k$ 个关键点不会直接（相邻）连接。所以应当使用剩下的 $n-k$ 个点。

而这时我们可以使用**状压 DP** 来求解。用 $f(i,S)$ 表示以 $i$ 为根的一棵树，包含集合 $S$ 中所有点的最小边权值和。

考虑状态转移：

- 首先对连通的子集进行转移，$f(i,S)\leftarrow \min(f(i,S),f(i,T)+f(i,S-T))$。
- 在当前的子集连通状态下进行边的松弛操作，$f(i,S)\leftarrow \min(f(i,S),f(j,S)+w(j,i))$。

松弛操作的表达式与最短路模型的三角形不等式相似，所以对于每个 $S$，将图跑一次最短路即可。

总时间复杂度为 $O(n\times 3^k + m\log(m) \times 2^k)$。

**注意**：不开 longlong 和 O2 会喜提 WA 和 TLE 的大礼包哟。
### Code

```cpp
#include<bits/stdc++.h>
#define ri register int
#define rll register long long
using namespace std;

typedef long long ll;
typedef unsigned long long ull;
typedef pair<ll,int> P;
const ll INF=0x3f3f3f3f3f3f3f3f;
const int N=1e5+10, M=4e5+10;
int n,m,k;
struct graph{
    int to,Next,edge;
}e[M];
int head[N],tot;
int a[6];
ll f[N][40];bitset<N>vis;
priority_queue<P, vector<P>, greater<P> > q;

template<typename T>inline void read(T &x){
    char ch=getchar();int fx=0;x=0;
    for( ;!isdigit(ch);ch=getchar()) fx|=(ch=='-');
    for( ;isdigit(ch);ch=getchar()) x=x*10+(ch-'0');
    x=(fx?-x:x);
}
template<typename T>inline void write(T x){
    if(x<0) putchar('-'), x=-x;
    if(x>9) write(x/10);
    putchar(x%10^'0');
}

inline void add(int x, int y, int z){
    e[++tot]={y,head[x],z};
    head[x]=tot;
}

void dijkstra(int s){
    vis.reset();
    while(!q.empty()){
        int u=q.top().second; q.pop();
        if(vis[u]) continue; vis[u]=1;
        for(ri i=head[u]; i;i=e[i].Next){
            int v=e[i].to;ll w=e[i].edge;
            if(f[v][s]>f[u][s]+w){
                f[v][s]=f[u][s]+w;
                q.push({f[v][s],v});
            }
        }
    }
}

int main(){
    read(n), read(k), read(m);
    memset(f,INF,sizeof f);
    for(ri i=1;i<=k;i++)
        read(a[i]), f[a[i]][1<<(i-1)]=0;
    for(ri i=1,u,v,w;i<=m;i++){
        read(u), read(v), read(w);
        add(u,v,w), add(v,u,w);
    }
    for(ri s=1;s<(1<<k);s++){
        for(ri i=1;i<=n;i++){
            for(ri j=s&(s-1); j;j=s&(j-1))// 遍历子图
                f[i][s]=min(f[i][s],f[i][j]+f[i][s^j]);
            if(f[i][s]!=INF) q.push({f[i][s],i});
        }
        dijkstra(s);
    }
    ll ans=INF;
    for(ri i=1;i<=n;i++) ans=min(ans,f[i][(1<<k)-1]);
    write(ans), cout<<'\n';
    return 0;
}
```
