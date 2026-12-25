## 简要题意

给出一个 $n$ 个点的树，第 $i$ 个点点权为为 $a_i$，求本质不同有序二元组数量。

定义两个有序二元组本质相同，当且仅当将树上从第一个元素到第二个元素的路径上所有点的点权记录下来，得到的两个序列完全相同。

$1\leq n\leq 10^5,1\leq a_i\leq 10$，树的叶子数量不大于 $20$。

## 思路

看到本质不同，想到 SAM（Burnside 就算了吧）。

一个直观的思路为枚举有序二元组，将两点路径上的所有点权组成一个字符串，插进 `map` 里，但是这样子肯定炸。

我们可以从一个点开始遍历，从根节点到叶子节点的点权构成一个字符串，插进 GSAM 中，但是路径不一定在根节点到叶子节点上（也就是说，LCA 不一定为路径端点），下面将这种路径称为不好的，其他的就是好的。

那怎么办？我们发现对于路径 $(u,v)$，假如以 $u$ 为根，那这个路径就是好的（显然）。

推而广之，我们可以以 $u$ 的子树中某一个叶子节点为根，$(u,v)$ 同样也是好的。

所以我们可以枚举每个叶子当根，维护一个 GSAM。

最后 GSAM 中所有本质不同的子串都是一段路径，统计一下即可。

## 代码

```cpp
#include <bits/stdc++.h>
#define link __ytxy_ak_ioi
using namespace std;

const int N = 1e5 * 20 + 5, M = 11, N2 = 1e5 + 5;

int trans[N << 1][M];
int link[N << 1], len[N << 1], cur, tot;

int extend(int c, int cur){
	int x=cur;cur=trans[cur][c];len[cur]=len[x]+1;
	for(x = link[x];(~x)&&(!trans[x][c]);x=link[x]) trans[x][c] = cur;
	if(!(~x)){link[cur]=0;return cur;}
	int y=trans[x][c];
	if(len[y]==len[x]+1){link[cur]=y;return cur;}
	int u=(++tot),d=y;
	link[u]=link[y];link[d]=link[cur]=u;len[u]=len[x]+1;
	for(int i=0;i<10;i++) trans[u][i] = len[trans[d][i]] == 0 ? 0 : trans[d][i];
	for(;(~x)&&(trans[x][c]==y);x=link[x]) trans[x][c] = u;
    return cur;
}

void build(){
    queue<pair<int,int> > q;
    for(int i=0;i<10;i++){
        if(trans[0][i]) q.push(make_pair(i, 0));
    }
    while(!q.empty()){
        auto top = q.front();
        q.pop();
        int u = extend(top.first, top.second);
        for(int i=0;i<10;i++){
            if(trans[u][i]) q.push(make_pair(i, u));
        }
    }
}

int n, a[N], c;

struct edge{
    int nxt, to;
} g[N2 << 1];
int head[N], ec, deg[N];

void add(int u, int v){
    g[++ec].nxt = head[u];
    g[ec].to = v;
    head[u] = ec;
}

int buf[N], bftt;

void insert(){
    int cur = 0;
    for(int i=1;i<=bftt;i++){
        if(!trans[cur][buf[i]]) trans[cur][buf[i]] = ++tot;
        cur = trans[cur][buf[i]];
    }
}

void dfs(int u, int fa){
    buf[++bftt] = a[u];
    if(deg[u] == 1 && fa){
        insert();
        return;
    }
    for(int i=head[u];i;i=g[i].nxt){
        int v = g[i].to;
        if(v == fa) continue;
        dfs(v, u);
        bftt--;
    }
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    link[0] = -1;
    cin >> n >> c;
    for(int i=1;i<=n;i++) cin >> a[i];
    for(int i=1, u, v;i<n;i++){
        cin >> u >> v;
        add(u, v);add(v, u);deg[u]++;deg[v]++;
    }
    for(int i=1;i<=n;i++){
        if(deg[i] == 1) dfs(i, 0);
        bftt = 0;
    }
    build();
    long long ans = 0;
    for(int i=1;i<=tot;i++) ans += len[i] - len[link[i]];
    cout << ans;
    return 0;
}
```
