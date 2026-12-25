## 引言

这道题是个树上路径问题，是一道套路题，我们考虑点分治求解。

## 一、记录路径信息

点分治的题目基本上都是考虑如何拼接路径，所以枚举 $rt$ 后，对于从重心 $rt$ 出发到某个节点 $v$ 的路径，我们记录三个信息：

| 字段     | 含义                                            |
| :----- | :-------------------------------------------- |
| `mna`  | 路径上所有 $a$ 的最小值                                |
| `sumb` | 路径上所有 $b$ 的和，但不包含 $b_{rt}$                    |
| `col`  | 该路径属于 $rt$ 的哪一棵子树（若路径只包含 $rt$ 本身，则 $col = 0$） |

特别地，只包含 $rt$ 的路径信息为：

$$
(mna, sumb, col) = (a_{rt},\; 0,\; 0)
$$

由于一条路径不止可以和前面的路径产生贡献，所以我们考虑记录所有路径后再统一计算答案。

## 二、枚举路径

假设当前枚举的路径为 $P$，另一条已处理过的路径为 $Q$。\
若 $P$ 和 $Q$ 不在同一子树（或其中一条就是 $rt$ 本身），则它们可以在 $rt$ 处拼接成一条完整路径。

- 拼接后的 $a$ 最小值为：

$$
\min(mna_P, mna_Q)
$$

- 拼接后的 $b$ 总和为：

$$
sumb_P + sumb_Q + b_{rt}
$$

我们发现 $\min$ 直接处理太难考虑，可能还要分讨，所以我们发挥我们已经记录了当前 $rt$ 下的全局路径的优势，将所有 $mna$ 值**从大到小**排序，再枚举当前路径 $P$，则对于之前已经处理的 $Q$ 而言，一定有 $mna_Q \ge mna_P$，即 $mna_P$ 为当前全局最小值。

因此：

$$
\min(mna_P, mna_Q) = mna_P
$$

得到条件：

$$
mna_P \times (sumb_Q + sumb_P) \ge V
$$

而我们已知 $sumb_P$，要使 $\sum b$ 最小，则我们要让 $sumb_Q$ 最小，根据公式，移项，注意因为是大于等于，所以做除法时要向上取整。

$$
sumb_Q \ge \left\lceil\frac{V}{mna}\right\rceil - sumb
$$

则我们需要找到满足条件的最小 $sum_Q$。

## 三、数据结构

这题的树状数组很有意思，单独拿出来讲一下。

首先，我们需要维护一个集合，它要支持：

- 插入一个值 $sumb_Q$，并附带其 `col`；
- 查询所有 $sumb_Q \ge \text{need}$ 的最小 $sumb_Q$，若最小值的 $col$ 与 $col_P$ 相等，则需要不与最小值 $col$ 相等的次小值。

由于标准的树状数组支持前缀最小，所以我们考虑反转 `update` 和 `query` 的操作来做到后缀最值查询。

每个树状数组节点维护两个值：**最小值**与**次小值**，并同时记录它们对应的 $col$。

查询时，若最小值对应的 $col$ 与当前路径相同，则改用次小值。

实现时因为值域太大，所以需要离散化一下再插入树状数组。

:::info[有些细节在代码里（借鉴了_2eyks 巨佬的）]
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int, int>
using namespace std;
const int N = 3e5 + 5, inf = 1e18;
int ans = inf, n, k, mn, rt, tot, tmp, len, a[N], b[N], sz[N], vis[N], tb[N];
vector<int> all;
struct node{
	int mna, sumb, col;
} dis[N];
vector<int> e[N];
struct bit{
    pii t[N][2];
    void init(int i){
    	for(; i; i -= (i & -i))
    		t[i][0] = t[i][1] = {inf, 0};
	}
    void update(int i, pii x){//倒着插维护后缀
        int val = x.first, pos = x.second;
        for(; i; i -= (i & -i)){
            if(t[i][0].first > val){
                if(t[i][0].second != pos)
                	t[i][1] = t[i][0];
                t[i][0] = x;
            }else if(t[i][1].first > val && t[i][0].second != pos)
            	t[i][1] = x;
        }
    }
    pair<pii, pii> query(int i){//第一个 pii 维护最小值，第二个维护次小值
    	pii mn = {inf, 0}, mn2 = {inf, -1};
    	for(; i <= len; i += (i & -i)){
    		if(mn.first > t[i][0].first){
    			if(mn.second != t[i][0].second)
    				mn2 = mn;
    			mn = t[i][0];
			}else if(mn2.first > t[i][0].first && mn.second != t[i][0].second){
				mn2 = t[i][0];
			}
			if(mn2.first > t[i][1].first && mn.second != t[i][1].second)
				mn2 = t[i][1];
		}
		return {mn, mn2};
	}
} tr;
void get_sz(int u, int f){
	sz[u] = 1;
	for(int v : e[u]){
		if(vis[v] || v == f) continue;
		get_sz(v, u);
		sz[u] += sz[v];
	}
}
void get_rt(int u, int f){
	int res = 0;
	for(int v : e[u]){
		if(vis[v] || v == f) continue;
		get_rt(v, u);
		res = max(res, sz[v]);
	}
	res = max(res, tot - sz[u]);
	if(res < mn) mn = res, rt = u;
}
void get_dis(int u, int f, int minn, int len, int col) {
	dis[++tmp] = {minn, len, col};//维护路径
	for(int v : e[u]){
		if(vis[v] || v == f) continue;
		get_dis(v, u, min(minn, a[v]), len + b[v], col);
	}
}
bool cmp(node i, node j){
	return i.mna > j.mna;
}
void solve(int u){
	get_sz(u, 0);
	tot = sz[u], mn = inf;
	get_rt(u, 0);
	tmp = 0;
	all.clear();
	dis[++tmp] = {a[rt], 0, 0};
	for(int v : e[rt]){
		if(vis[v]) continue;
		get_dis(v, rt, min(a[rt], a[v]), b[v], v);//暴力找出 rt 到子树内每个节点的路径信息，并维护当前节点所属子树，方便后续处理
	}
	sort(dis + 1, dis + 1 + tmp, cmp);//按 mna 排序
	for(int i = 1; i <= tmp; i++)
		tb[i] = b[rt] + dis[i].sumb;
	sort(tb + 1, tb + 1 + tmp); //离散化
	len = unique(tb + 1, tb + 1 + tmp) - tb - 1;//对 sumb 离散
	for(int i = 1; i <= tmp; i++){
		int mna = dis[i].mna, sumb = dis[i].sumb, col = dis[i].col;
		int need = (k + mna - 1) / mna - sumb;
		int pos = lower_bound(tb + 1, tb + 1 + len, need) - tb;
		
		auto res = tr.query(pos);
		pii mn1 = res.first, mn2 = res.second;
		if(col != mn1.second)//要在不同子树内
			ans = min(ans, sumb + mn1.first);
		else
			ans = min(ans, sumb + mn2.first);
		pos = upper_bound(tb + 1, tb + 1 + len, sumb + b[rt]) - tb - 1;
		tr.update(pos, {sumb + b[rt], col});
		all.emplace_back(pos);
	}
	for(int i : all) //修复树状数组更新过的位置，为下次分治做准备（直接memset）会炸
		tr.init(i);
	vis[rt] = 1;
	int cur = rt;
	for(int i = 0; i < e[cur].size(); i++){
		int v = e[cur][i];
		if(!vis[v])
			solve(v);
	}
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin >> n >> k;
    for (int i = 0; i < N; i++)
        tr.t[i][0] = tr.t[i][1] = {inf, 0};//初始化树状数组极大值
	for(int i = 1; i <= n; i++) {
        cin >> a[i] >> b[i];
        if(a[i] * b[i] >= k)//注意处理单点成为路径的情况
            ans = min(ans, b[i]);
    }
	for(int i = 1, u, v; i < n; i++){
		cin >> u >> v;
		e[u].emplace_back(v), e[v].emplace_back(u);
	}
	solve(1);
	cout << ans;
	return 0;
}
```
:::
