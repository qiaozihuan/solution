前置知识：树上启发式合并。

### 做法

首先我们无视掉换根操作。

我们发现询问与子树有关，且不要求在线，直接将询问挂在点上，进行树上启发式合并。

对于 $x$ 的子树跑树上启发式合并，枚举 $y$ 子树内的每一种颜色计算答案。

我们发现这样在 $y$ 子树内颜色很多的情况下是 $\mathcal{O}(nm)$ 的，我们考虑对颜色的出现次数进行根号分治，设分治值为 $V$。

对于出现次数多的直接枚举计算答案，复杂度为 $\mathcal{O}(\frac{nm}{V})$。

对于出现次数少的，我们无法在询问时处理,考虑在树上启发式合并的过程中使用 $\mathcal{O}(1) - \mathcal{O}(\sqrt{n})$ 分块 维护每个点在 $x$ 子树中同色的点的数量，在询问时对子树求和，复杂度为 $\mathcal{O}(n V \log n\ + \ m\sqrt{n})$。

考虑换根，我们发现这个换根是假的，换根后一个点的子树只有三种可能：原子树，整颗树，整颗树扣掉一个子树，分类讨论一下即可。

在 $V = \frac{\sqrt{m \log n}}{\log n}$ 时复杂度为 $\mathcal{O}(n \sqrt{m \log n})$。

### 实现

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5, M = 5e5 + 5, V = 300, B = 300;
int n, q, a[N], ans[M], RT = 1;
int dfn[N], sum[N], son[N], dcnt, top[N], f[N], vv[N], dis[N];
int cnt[N], cntt[N], id[N], cnt2[N][N / V + 5];
long long anss[N];
vector<int> co[N], imp;
vector<int> v[N];
struct Node{
	int x, id, op;
};

struct Block{
	int sum[N], sum2[N], id[N];
	Block(){
		for(int i = 1; i < N; i++)id[i] = (i - 1) / B + 1;
	}
	void modify(int x, int y){
		sum[x] += y, sum2[id[x]] += y;
	}
	int query(int r){
		if(r == 0)return 0;
		int ans = 0;
		for(int i = (id[r] - 1) * B + 1; i <= r; i++)ans += sum[i];
		for(int i = 1; i < id[r]; i++)ans += sum2[i];
		return ans;
	}
}Block;

vector<Node> v2[N];
void dfs(int x, int fa){
	sum[x] = 1;
	dis[x] = dis[fa] + 1;
	cnt2[x][id[a[x]]] = 1;
	for(int i : v[x]){
		if(i != fa){
			dfs(i, x);
			sum[x] += sum[i];
			if(sum[i] > sum[son[x]])son[x] = i;
			for(int j = 1; j <= imp.size(); j++)cnt2[x][j] += cnt2[i][j];
		}
	}
}
void dfs2(int x, int fa){
	dfn[x] = ++dcnt, f[x] = fa;
	vv[dfn[x]] = x;
	if(son[x]){
		top[son[x]] = top[x];
		dfs2(son[x], x);
	}
	for(int i : v[x]){
		if(i != fa && i != son[x]){
			top[i] = i;
			dfs2(i, x);
		}
	}
}
int query(int x, int k){
	while(dfn[x] - dfn[top[x]] + 1 <= k)k -= (dfn[x] - dfn[top[x]] + 1), x = f[top[x]];
	return vv[dfn[x] - k];
}

void clear(int x, int fa){
	if(cnt[a[x]] > V)cntt[a[x]]--;
	else for(int i : co[a[x]])Block.modify(dfn[i], -1);
	for(int i : v[x]){
		if(i != fa)clear(i, x);
	}
}
void insert(int x, int fa){
	if(cnt[a[x]] > V)cntt[a[x]]++;
	else for(int i : co[a[x]])Block.modify(dfn[i], 1);
	for(int i : v[x]){
		if(i != fa)insert(i, x);
	}
}
long long query(int x){
	long long ans = Block.query(dfn[x] + sum[x] - 1) - Block.query(dfn[x] - 1);
	for(int i : imp)ans += cntt[i] * 1ll * cnt2[x][id[i]];
	return ans;
}
void DSU(int x, int fa){
	for(int i : v[x]){
		if(i != fa && i != son[x]){
			DSU(i, x);
			clear(i, x);
		}
	}
	if(son[x]){
		DSU(son[x], x);
		for(int i : v[x]){
			if(i != fa && i != son[x]){
				insert(i, x);
			}
		}
	}
	if(cnt[a[x]] > V)cntt[a[x]]++;
	else for(int i : co[a[x]])Block.modify(dfn[i], 1);
	if(x != 1){
		for(auto i : v2[x]){
			ans[i.id] += query(i.x) * i.op;
		}
	}else{
		for(int i = 1; i <= n; i++){
			anss[i] = anss[i - 1] + cnt[a[vv[i]]];
		}
		for(auto i : v2[x]){
			ans[i.id] += (anss[dfn[i.x] + sum[i.x] - 1] - anss[dfn[i.x] - 1]) * i.op;
		}
	}
	
}
signed main(){
	cin >> n >> q;
	vector<int> vis;
	for(int i = 1; i <= n; i++){
		cin >> a[i];
		vis.push_back(a[i]);
	}
	sort(vis.begin(), vis.end());
	for(int i = 1; i <= n; i++){
		a[i] = lower_bound(vis.begin(), vis.end(), a[i]) - vis.begin() + 1;
		cnt[a[i]]++;
		co[a[i]].push_back(i);
	}
	for(int i = 1; i <= n; i++){
		if(cnt[i] > V)imp.push_back(i), id[i] = imp.size();
	}
	for(int i = 1, x, y; i < n; i++){
		cin >> x >> y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	dfs(1, 0);
	dfs2(1, 0);
	for(int i = 1, op, x, y; i <= q; i++){
		cin >> op >> x;
		if(op == 1)RT = x, ans[i] = -1000000000;
		else{
			cin >> y;
			if(dfn[RT] > dfn[x] && dfn[RT] < dfn[x] + sum[x] && dfn[RT] > dfn[y] && dfn[RT] < dfn[y] + sum[y]){
				int xx = query(RT, dis[RT] - dis[x] - 1), yy = query(RT, dis[RT] - dis[y] - 1);
				v2[1].push_back({1, i, 1});
				v2[1].push_back({xx, i, -1});
				v2[1].push_back({yy, i, -1});
				v2[xx].push_back({yy, i, 1});
			}else if(dfn[RT] > dfn[x] && dfn[RT] < dfn[x] + sum[x]){
				int xx = query(RT, dis[RT] - dis[x] - 1);
				if(y == RT)y = 1;
				v2[1].push_back({y, i, 1});
				v2[xx].push_back({y, i, -1});
			}else if(dfn[RT] > dfn[y] && dfn[RT] < dfn[y] + sum[y]){
				int yy = query(RT, dis[RT] - dis[y] - 1);
				if(x == RT)x = 1;
				v2[1].push_back({x, i, 1});
				v2[yy].push_back({x, i, -1});
			}else{
				if(x == RT)x = 1;
				if(y == RT)y = 1;
				v2[x].push_back({y, i, 1});
			}
		}
	}
	DSU(1, 0);
	for(int i = 1; i <= q; i++){
		if(ans[i] != -1000000000)cout << ans[i] << '\n';
	}
	return 0;
}
``````

#### 运行效率

看上去该做法比莫队做法多了一个 $\sqrt{\log n}$，但是因为该做法拆询问拆出来的个数少很多，所以拿到了最优解。

![](https://cdn.luogu.com.cn/upload/image_hosting/zi00b7d1.png)
