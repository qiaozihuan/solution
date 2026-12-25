## 题意
给定 $n$ 个点 $m$ 条边的简单无向连通图，询问是否存在以下两种情况之一：

- 存在 $\left \lceil \dfrac n 6 \right \rceil$ 条**不同**的路径覆盖图上的所有点（以下简称“路径条件”）。
  
- 存在 $\Big \lfloor \dfrac n 3 \Big\rfloor$ 个**互不相邻**的点（以下简称“点条件”）。

如果存在，则输出其中任意一种情况的信息，否则输出 `Poor lnlhm!`。

## 分析
对于一整张图来说，题目所给出的条件似乎太过宽松了。$\text{Subtask 2}$ 给了我们一些提示：如果是一棵树呢？我们或许可以用上树的一些性质。

对于路径条件，我们想到覆盖一棵树至少需要 $\left \lceil \dfrac{cnt}{2} \right \rceil$ 条路径，其中 $cnt$ 为树的叶子数。所以只需 $\left \lceil \dfrac n 6 \right \rceil \ge \left \lceil \dfrac{cnt}{2} \right \rceil$ 即可满足路径条件。但是具体应该如何选择路径呢？覆盖一棵树的路径数**等于** $\left \lceil \dfrac{cnt}{2} \right \rceil$，当且仅当所有路径的两端都是叶子（当路径数为奇数时，至多一条路径可以只有一端为叶子）。对于一组叶子 $u,v$，这样的路径为 $u \rightarrow \text{LCA}(u,v) \rightarrow v$，它所覆盖的点数与这三个点的深度有关。为了避免我们选到的路径都只能覆盖很少一部分点，也就是我们所选的两个叶子在较小的子树中这种情况，我们按 $\text{dfs}$ 序给叶子排序，每条路径选择第 $i$ 个叶子和第 $\Big(i+ \Big\lfloor \dfrac{cnt}{2} \Big\rfloor \Big)$ 个叶子就能最大程度避免这种情况，可以证明最后的所选出来的路径一定会覆盖所有节点。这里有一点需要注意：**如果根的度数为 $1$，那么它也应当被视为叶子**，它的 $\text{dfs}$ 序可以钦定为最大的。至于 $\left \lceil \dfrac n 6 \right \rceil > \left \lceil \dfrac{cnt}{2} \right \rceil$ 的情况，只需要放 $\Big(\left \lceil \dfrac n 6 \right \rceil - \left \lceil \dfrac{cnt}{2} \right \rceil\Big)$ 条形如 $i \rightarrow i$ 的路径补上就行了。

对于点条件，我们观察到**所有叶子必定互不相邻**，所以至少这些叶子节点都是符合条件的点。如果路径条件满足不了，即 $\left \lceil \dfrac n 6 \right \rceil < \left \lceil \dfrac{cnt}{2} \right \rceil$，实际上就会满足 $\Big \lfloor \dfrac n 3 \Big\rfloor \le cnt$，也就是点条件，所以只需要在叶子中随便选出 $\Big \lfloor \dfrac n 3 \Big\rfloor$ 个输出就行了。

这时候你会发现一个有趣的东西：**不存在无解的情况，两种条件必然至少满足其一。** 对于一个确定的 $cnt$，路径条件 $\left \lceil \dfrac n 6 \right \rceil \ge \left \lceil \dfrac{cnt}{2} \right \rceil$ 和点条件 $\Big \lfloor \dfrac n 3 \Big\rfloor \le cnt$ 所覆盖出 $n$ 的取值范围其实是全集！

知道在一棵树上如何做后，在整张图上也就好办了，只需跑出 $\text{dfs}$ 树，然后按照上面的做法写就好了。

时间复杂度 $O(n^2)$。
## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1e3 + 10;
inline int read(){
    int x = 0, neg = 1;
    char c = getchar();
    while(!isdigit(c)){
        if(c == '-') neg = -1;
        c = getchar();
    }
    while(isdigit(c)){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * neg;
}
int n, m;
struct edge{int nex, to;} e[N * N];
int tot, head[N], dep[N], fa[N], lea[N], cnt;
bool vis[N], flag;
void add(int u, int v){
    e[++tot] = {head[u], v};
    head[u] = tot;
}
void dfs(int u, int f){
    int ch = 0;
    dep[u] = dep[f] + 1;
    fa[u] = f;
    vis[u] = 1;
    for(int i = head[u]; i ; i = e[i].nex){
        int v = e[i].to;
        if(v == f || vis[v]) continue;
        dfs(v, u);
        ch++;
    }
    if(ch == 0) lea[++cnt] = u;
    if(u == 1 && ch == 1) flag = 1;
}
void print(int u, int v){
    vector<int> L, R;
	while(u != v) {
		if(dep[u] > dep[v]) L.push_back(u), u = fa[u];
		else R.push_back(v), v = fa[v];
	}
    reverse(R.begin(),R.end());
	printf("%d ", L.size() + R.size() + 1);
	for(int i : L) printf("%d ", i);
	printf("%d ", u);
	for(int i : R) printf("%d ", i);
    printf("\n");
}
void getans(int mode){
    printf("%d\n", mode);
    if(mode == 2) for(int i = 1; i <= n / 3; i++) printf("%d ", lea[i]);
    else{
        if(flag) lea[++cnt] = 1;
        for(int i = 1; i + cnt / 2 <= cnt; i++) print(lea[i], lea[i + cnt / 2]);
        for(int i = (cnt + 1) / 2 + 1; i <= (n - 1) / 6 + 1; i++) printf("1 %d\n", i);
    }
}
int main(){
    n = read(), m = read();
    while(m--){
        int u = read(), v = read();
        add(u, v);
        add(v, u);
    }
    dfs(1, 0);
    if(cnt >= n / 3) getans(2);
    else if((n - 1) / 6 + 1 >= (cnt + 1) / 2) getans(1);
    else printf("Poor lnlhm!"); //其实并不会有无解情况
    return 0;
}
```
