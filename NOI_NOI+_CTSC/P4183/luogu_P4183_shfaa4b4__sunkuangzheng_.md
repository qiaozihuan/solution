**【题目分析】**

先考虑 $\mathcal{O}(n^2)$ 怎么做。

设 $f_u$ 表示距离点 $u$ 最近的叶子节点的距离，$dis_u$ 为当前的根节点到点 $u$ 的距离。显而易见的，如果农夫要从叶子节点出发抓到 Bessie，那这个农夫一定要比 Bessie 先到达某个子树的根节点，否则农夫永远追不上 Bessie。我们称这样的子树根节点为关键点。显然，关键点子树内一定可以只放一个农夫。

贪心地考虑，如果一个关键点地父亲也是关键点，那么这个子树没有控制的必要，我们可以少放一些农夫。即，我们要选择的关键点一定满足 $f_u \le d_u$ 且 $f_v > d_v$，其中 $v$ 是 $u$ 的父亲。于是我们每次钦定一个点为根， dfs 扫几遍即可。时间复杂度 $\mathcal O(n^2)$。

---
我们发现 $f_u$ 是节点的本质属性，与根节点无关。据此考虑优化。设 $d_u$ 为节点 $u$ 的度数，显然一个子树内 $\sum d_u = 2m-1$，其中 $m$ 是子树大小（不是 $2m-2$ 因为子树的根还会连接原树）。我们将上面的式子移项，得到 $\sum(2 - d_u)= 1$，这是一个关键结论。

现在我们求满足条件的点的数量，就转化为了求这些子树内 $2 - d$ 的和。记点 $u$ 的点权为 $2 - d_u$。我们用点分治来求答案，在树状数组里以 $f_i - dis_i$ 为下标，$2-d_i$ 为值，这样可以在遍历时快速查找小于等于 $dis_i$ 的点权和。记得减去算重的答案，使用容斥的思想。时间复杂度 $\mathcal {O}(n \log^2 n)$，一只 $\log$ 是点分治，另一只是树状数组。

---

代码实现上，`dfs1` 和 `dfs2` 是点分治所用的统计子树大小和树的重心，`dfs3` 遍历子树求距离，`dfs4` 是点分治的过程。`dpfs` 函数用来求 $f$ 数组。

记得插入树状数组时，给下标加上 $n$ 防止出现负数。

**【代码】**

```cpp
#include <bits/stdc++.h>
using namespace std;
const int maxn = 7e4+5;
struct edge{int to,nxt;}e[maxn*2];vector <int> acc;
int t[maxn*4],n,cnt,head[maxn],u,v,d[maxn],frt,son[maxn],f[maxn],vis[maxn],dis[maxn],siz[maxn],ms[maxn],mx,rt,ans[maxn];
void update(int x,int p){for(;x <= 2*n;x += x & -x) t[x] += p;}
int sum(int x){int res = 0;for(;x;x -= x & -x) res += t[x];return res;}
void add(int u,int v){e[++cnt].to = v,e[cnt].nxt = head[u],head[u] = cnt;}
void dfs1(int u,int fa){
    ms[u] = 0,siz[u] = 1;
    for(int i = head[u];i;i = e[i].nxt){
        int v = e[i].to;if(v == fa || vis[v]) continue;
        dfs1(v,u),siz[u] += siz[v];if(siz[v] > ms[u]) ms[u] = siz[v];
    }
}
void dfs2(int rn,int u,int fa){
    ms[u] = max(ms[u],siz[rn] - siz[u]);
    if(ms[u] < mx) mx = ms[u],rt = u;
    for(int i = head[u];i;i = e[i].nxt){
        int v = e[i].to;if(v == fa || vis[v]) continue;
        dfs2(rn,v,u);
    }
}
void dfs3(int u,int fa){
    acc.push_back(u);
    for(int i = head[u];i;i = e[i].nxt){
        int v = e[i].to;if(v == fa || vis[v]) continue;
        dis[v] = dis[u] + 1,dfs3(v,u);
    }
}
void calc(int u,int _dis,int k){
    acc.clear(),dis[u] = _dis,dfs3(u,0);
    for(int i : acc) update(-dis[i] + f[i] + n,d[i]);
    for(int i : acc) update(-dis[i] + f[i] + n,-d[i]),ans[i] += sum(dis[i] + n) * k,update(-dis[i] + f[i] + n,d[i]);
    for(int i : acc) update(-dis[i] + f[i] + n,-d[i]);
}
void dfs4(int u){
    mx = 1e9;dfs1(u,0),dfs2(u,u,0),calc(rt,0,1),vis[rt] = 1;
    for(int i = head[rt];i;i = e[i].nxt){
        int v = e[i].to;if(vis[v]) continue;
        calc(v,1,-1);dfs4(v);
    }
}
void dpfs1(int u,int fa){
    if(d[u] == 1) return f[u] = 0,void();
    f[u] = 1e9;
    for(int i = head[u];i;i = e[i].nxt){
        int v = e[i].to;if(v == fa || vis[v]) continue;dpfs1(v,u);
        f[u] = min(f[u],f[v] + 1);
    }
}
void dpfs2(int u,int fa){
    if(d[u] == 1) return ;
    for(int i = head[u];i;i = e[i].nxt){
        int v = e[i].to;if(v == fa || vis[v]) continue;
        f[v] = min(f[v],f[u] + 1);dpfs2(v,u);
    }
}
int main(){
    cin >> n;
    for(int i = 1;i < n;i ++) cin >> u >> v,add(u,v),add(v,u),d[u] ++,d[v] ++;
    for(int i = 1;i <= n;i ++) d[i] = 2 - d[i];
    for(int i = 1;i <= n;i ++) if(d[i] != 1){frt = i;break;} //找到一个非叶子节点出发
    dpfs1(frt,0),dpfs2(frt,0),dfs4(frt);
    for(int i = 1;i <= n;i ++) cout << ans[i] << "\n";
}
```
