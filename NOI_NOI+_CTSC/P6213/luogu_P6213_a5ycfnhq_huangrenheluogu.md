这个，$O(n)$ 的树形 dp 应该非常显然。

但是有几个限制条件：

- 每次进入的次数不能超过 $k_i$。

其实这里出题人很良心，因为进入迷宫也算进入一次。这样每一个点就有一个“父节点”了。根的父节点可以认为是虚拟原点。

所以，每个节点最多只能和 $k_i-1$ 个儿子算贡献。

- 需要成功救下小 c，即必须走到 $d$。

如果不考虑这个条件，就是换根的时候每个点儿子算前 $k_i-1$ 的贡献就好了。

如果必须走到 $d$，看着不是很好办，因为我们需要知道 $d$ 在当前节点 $x$ 的什么方位，然后必须统计那个方位的贡献。

但是，我们可以转换思路，让 $d$ 成为父节点转移过来的点。

因为父节点对于一个节点来说是比较特殊的，而且只有一个，所以可以强制加入父节点的贡献。

先看一下第一次 dfs 的过程。

简要地说，就是得到儿子的贡献，然后排序，在儿子节点里出来之后显然不会走回去了，这个贪心应该没问题。

```cpp
inline bool cmp(node x, node y){
	return x.x > y.x;
}
inline void dfs(int x, int ff = 0){
	fa[x] = ff;
	for(int i = fir[x]; i ; i = nxt[i]){
		if(son[i] == ff) continue ;
		dfs(son[i], x);
		vec[x].pb((node){f[son[i]] + w[i], son[i]});
	}
	sort(vec[x].begin(), vec[x].end(), cmp);
	for(int i = 0; i < vec[x].size(); i++) id[vec[x][i].id] = i;
	for(int i = 0; i < vec[x].size() && i < k[x] - 1; i++) f[x] += vec[x][i].x, now[x] = i + 1;
//	printf("x & f[x] : %lld %lld\n", x, f[x]);
}
```

这里，用 $now_x$ 记录一个节点用了几个儿子，可以方便换根。

下面是换根，感觉可以算重点。

换根的参数我记了两个，点 $x$ 和父节点的贡献 $wfa$。

首先，对于每一个不是 $d$ 的节点 $x$，我们应该用 $wfa$ 更新 $f_x$。

- 如果只能进入一次，那么显然不能满足我们的要求，直接 return（这一部分是特判）。

- 如果儿子已经达到了 $k_x-1$ 个，那么显然要删掉一个代价最小的，注意我们 $now_x$ 记录用了几个儿子，也要减 $1$。

- 加上父节点贡献。

```cpp
if(x != d){
//	printf("%lld %lld %lld\n", x, vec[x].size(), k[x] - 1);
	if(k[x] == 1) return ;
	if(now[x] == k[x] - 1) f[x] -= vec[x][--now[x]].x;
	f[x] += wfa;
}
```

下面是父节点在更改的时候需要变化一下 $f_x$，因为在父节点变成 $son$ 的儿子的过程中，可能父节点中的一部分贡献是 $son$ 的，那么要减掉，同时尽可能多地加上贡献。

我们在 `dfs` 函数中记录了一个 `id`，用的就是存储一个儿子在父节点中排名第几。

所以，我们在转移之前要这么干，下面是伪代码：

```
如果儿子计算了贡献:
	去掉贡献。
    	如果可以增加贡献：
        	增加贡献。
```

注意，增加贡献的时候，也要判断增加的贡献是不是下面这个儿子的。

返回的时候记得减掉。

```cpp
for(int i = fir[x]; i ; i = nxt[i]){
	if(son[i] == fa[x]) continue ;
	if(id[son[i]] < now[x]){
		f[x] -= vec[x][id[son[i]]].x;
		if(now[x] < vec[x].size() && now[x] != id[son[i]]) f[x] += vec[x][now[x]].x;
		if(now[x] + 1 < vec[x].size() && now[x] == id[son[i]]) f[x] += vec[x][now[x] + 1].x;
	}
	dfs2(son[i], f[x] + w[i]);
	if(id[son[i]] < now[x]){
		f[x] += vec[x][id[son[i]]].x;
		if(now[x] < vec[x].size() && now[x] != id[son[i]]) f[x] -= vec[x][now[x]].x;
		if(now[x] + 1 < vec[x].size() && now[x] == id[son[i]]) f[x] -= vec[x][now[x] + 1].x;
	}
}
```

完整代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define pb push_back
using namespace std;
const int N = 1e5 + 5;
int n, d, ans, x, y, z, fir[N], nxt[N << 1], son[N << 1], w[N << 1], tot, k[N], f[N], tem, fa[N], id[N], now[N];
struct node{
	int x, id;
};
vector<node>vec[N];
inline void add(int x, int y, int z){
	nxt[++tot] = fir[x];
	fir[x] = tot;
	son[tot] = y;
	w[tot] = z;
}
inline bool cmp(node x, node y){
	return x.x > y.x;
}
inline void dfs(int x, int ff = 0){
	fa[x] = ff;
	for(int i = fir[x]; i ; i = nxt[i]){
		if(son[i] == ff) continue ;
		dfs(son[i], x);
		vec[x].pb((node){f[son[i]] + w[i], son[i]});
	}
	sort(vec[x].begin(), vec[x].end(), cmp);
	for(int i = 0; i < vec[x].size(); i++) id[vec[x][i].id] = i;
	for(int i = 0; i < vec[x].size() && i < k[x] - 1; i++) f[x] += vec[x][i].x, now[x] = i + 1;
//	printf("x & f[x] : %lld %lld\n", x, f[x]);
}
inline void dfs2(int x, int wfa = 0){
//	printf("x = %lld  ; wfa = %lld\n", x, wfa);
	if(x != d){
//		printf("%lld %lld %lld\n", x, vec[x].size(), k[x] - 1);
		if(k[x] == 1) return ;
		if(now[x] == k[x] - 1) f[x] -= vec[x][--now[x]].x;
		f[x] += wfa;
	}
	ans = max(ans, f[x]);
//	printf("%lld %lld\n", x, f[x]);
	for(int i = fir[x]; i ; i = nxt[i]){
		if(son[i] == fa[x]) continue ;
		if(id[son[i]] < now[x]){
			f[x] -= vec[x][id[son[i]]].x;
			if(now[x] < vec[x].size() && now[x] != id[son[i]]) f[x] += vec[x][now[x]].x;
			if(now[x] + 1 < vec[x].size() && now[x] == id[son[i]]) f[x] += vec[x][now[x] + 1].x;
		}
		dfs2(son[i], f[x] + w[i]);
		if(id[son[i]] < now[x]){
			f[x] += vec[x][id[son[i]]].x;
			if(now[x] < vec[x].size() && now[x] != id[son[i]]) f[x] -= vec[x][now[x]].x;
			if(now[x] + 1 < vec[x].size() && now[x] == id[son[i]]) f[x] -= vec[x][now[x] + 1].x;
		}
	}
}
signed main(){
	scanf("%lld%lld", &n, &d);
	for(int i = 1; i < n; i++){
		scanf("%lld%lld%lld", &x, &y, &z);
		add(x, y, z), add(y, x, z);
	}
	for(int i = 1; i <= n; i++) scanf("%lld", &k[i]);
	dfs(d);
	dfs2(d);
	printf("%lld\n", ans);
	return 0;
}
```
