## 题意

给定一个仙人掌（无向连通图的基础上保证没有任意两个环共边），求其中最远的两个点的距离，$u,v$ 之间的距离定义为 $u$ 到 $v$ 的最短路（边权均为 $1$）。

$n\le 50000,m\le 10000$。

## 解法

考虑建圆方树，定个根，然后枚举最长路端点的 lca 进行树形 dp。设当前节点是 $u$。

### $\bold u$ 是圆点

类似于树上直径，考虑用最长路 + 不来自于同一棵子树的次长路来表示直径。设 $f(u)$ 表示最长路长度，$g(u)$ 表示次长路。设它的所有方点儿子是 $S$，再枚举 $p\in S$ 去枚举 $p$ 的圆点儿子 $v$，则 $v$ 对 $u$ 的贡献就由以 $v$ 为端点的最长路加上 $u,v$ 在 $p$ 代表的环上的最长距离。$u,v$ 在环上走的最短路的距离（记为 $d(u,v)$）就是枚举 $v$ 走顺时针还是逆时针到达 $u$ 更近，计算距离时对每个环记录一下每个点在环上的相对位置然后做差即可。对于 $p$ 算完所有 $v$ 得到 $res=\max_v(d(u,v)+f(v))$，拿着 $res$ 去更新 $f(u),g(u)$ 即可；最终 $u$ 对答案的贡献就是 $f(u)+g(u)$。

### $\bold u$ 是方点

不妨按环上逆时针的顺序枚举 $u$ 的圆点儿子，设当前枚举到 $p$，考虑处理 $p$ 和已经枚举过的儿子的贡献。如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/mn51v5wo.png)

图中灰色部分表示还没枚举过，蓝色部分中的点表示顺时针走到 $u$ 更近，红色表示逆时针更近，橙色、灰色数字表示环上点逆时针的标号。在 $p$ 逆时针移动的过程中，红色部分与蓝色部分的分界线也跟着逆时针旋转。这可以看成每移动一次 $p$ 就给红色部分往最前面加一个点、（可能）给红色部分最后删一个点并把这个点加到蓝色部分。

记点 $q$ 的标号是 $id_q$，环上一共 $m$ 个点。设红色部分点的集合为 $R$，蓝色为 $B$，则 $p$ 对答案的贡献等于
$$
f(p)+\max\left(id_p+\left(\max_{q\in R}f(q)-id_q\right),\left(\max_{q\in B}id_q+m+f(q)\right)-id_p\right)
$$
对于 $\max$ 里，由于红色部分形如队列、蓝色部分只会增多元素，所以用一个单调对列维护 $\max_{q\in R}$ 的部分、后者直接记个当前最大值即可。

总时间复杂度 $O(n+m)$。

## 代码

tips：求圆方树时可以先求出原图的一个定根的 dfs 生成树，dfs 生成树里不会有横插边，那么每个点双连通分量就对应了一条返祖边 $(u,v)$ 从 $u$ 到 $v$ 路径上的所有点。

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=5e4+5,maxm=1e7+5;
int n,m;struct Edge{int to,nxt;}e[maxm<<1],t[maxn<<3];int head[maxn],thead[maxn<<2],ecnt,tcnt;
inline void addEdge(int u,int v){e[++ecnt]=Edge{v,head[u]},head[u]=ecnt;}
inline void addTreeEdge(int u,int v){t[++tcnt]=Edge{v,thead[u]},thead[u]=tcnt;}
bool used[maxn],vis[maxn],mrk[maxn];int fa[maxn];int pub_arr[maxn<<3],pub_len;int*cir[maxn],len[maxn],cnt;
void dfs0(int u,int f){
    // cerr<<"[dfs0] "<<u<<'\n';
    used[u]=vis[u]=1,fa[u]=f;for(int i=head[u],v;i;i=e[i].nxt)if((v=e[i].to)!=f){
        if(used[v]){
            if(!vis[v])continue;cir[++cnt]=pub_arr+pub_len,pub_arr[++pub_len]=u,len[cnt]=1;int _=u;
            do{mrk[u]=1,u=fa[u],pub_arr[++pub_len]=u,len[cnt]++;}while(u!=v);u=_;
            for(int i=1;i<=len[cnt];i++)addTreeEdge(cir[cnt][i],cnt+n),addTreeEdge(cnt+n,cir[cnt][i]);
        }else dfs0(v,u);
    }vis[u]=0;
}int f[maxn],g[maxn],ans;deque<int>q;
void dfs(int u,int fa){
    for(int i=thead[u],v;i;i=t[i].nxt)if((v=t[i].to)!=fa)dfs(v,u);
    // cerr<<"[dfs] "<<u<<'\n';
    if(u<=n){
        f[u]=g[u]=0;
        for(int i=thead[u],p;i;i=t[i].nxt)if((p=t[i].to)!=fa){
            int cur=0;p-=n;int x;for(int j=1;j<=len[p];j++)if(cir[p][j]==u){x=j;break;}
            for(int y=1;y<=len[p];y++)if(x!=y)chkmax(cur,f[cir[p][y]]+min(abs(x-y),len[p]-abs(x-y)));
            if(cur>f[u])g[u]=f[u],f[u]=cur;else if(cur>g[u])g[u]=cur;
        }chkmax(ans,f[u]+g[u]);
        // cerr<<"length: "<<f[u]<<' '<<g[u]<<'\n';
    }else{
        u-=n,q.clear();int B=-inf;for(int i=1;i<=len[u];i++)if(cir[u][i]!=fa){
            while(!q.empty()&&len[u]+q.front()-i<i-q.front())chkmax(B,q.front()+len[u]+f[cir[u][q.front()]]),q.pop_front();
            chkmax(ans,f[cir[u][i]]+max(q.empty()?-inf:(f[cir[u][q.front()]]+i-q.front()),B-i));
            // cerr<<cir[u][i]<<": "<<ans<<'\n';
            int cur=f[cir[u][i]]-i;while(!q.empty()&&f[cir[u][q.back()]]-q.back()<cur)q.pop_back();q.push_back(i);
        }
    }
    // cerr<<"ans: "<<ans<<'\n';
}
bool MemoryED;int main(){
    scanf("%d%d",&n,&m);for(int i=1,k,u,v;i<=m;i++){scanf("%d",&k),v=0;while(k--){scanf("%d",&u);if(v)addEdge(u,v),addEdge(v,u);v=u;}}
    dfs0(1,0);for(int u=2;u<=n;u++)if(!mrk[u]){
        // cerr<<"special: "<<u<<'\n';
        cir[++cnt]=pub_arr+pub_len,pub_arr[++pub_len]=u,len[cnt]=2,pub_arr[++pub_len]=fa[u];
        for(int i=1;i<=len[cnt];i++)addTreeEdge(cir[cnt][i],cnt+n),addTreeEdge(cnt+n,cir[cnt][i]);
    }dfs(1,0),printf("%d\n",ans);
    return 0;
}
```
