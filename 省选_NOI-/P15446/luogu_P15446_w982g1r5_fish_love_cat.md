有点难绷了，怎么会有在 dfs 里面 bfs 的，竞选最糖解。

---

小 B 在随机游走，于是可以看成一个盒子，根上有一个弹珠在往下滚，滚到叶子的时候就会滚出来掉在地上，你要接住弹珠。你知道盒子里的结构但是盒子有个盖子你看不到弹珠的位置，你可以打开盖子辅助决策，求打开盖子的次数期望。

考虑到一个点如果有多个儿子是叶子那其实和只有一个儿子是叶子是等价的，因为无论怎么样你都需要来到这里提高接住的概率，只不过有一个儿子的时候获胜概率是百分百。

所以接下来我们只讨论把同一个父亲的叶子合并的树。

注意到小 B 每回都会往下掉一格，所以小 A 可以知道弹珠的深度。

如果一个深度下只有一个叶子，那么直接去那里接住就好，不需要看。

如果至少有两个叶子，那么就不得不看了，避免走错路。

如果看了以后发现没有往叶子那边走，那么就得继续对往下跑的继续讨论。

容易发现去的方向的点是有限的，而且可以视作是子树上的一个游戏，而且规则与原游戏完全一致。

于是这就可以拆成子问题，树形 dp 即可。

得到的答案乘上跳到这个子问题的概率最后整个加起来就做完了。

拆子问题我们用 dfs 处理树形 dp 一样的东西。

每个子问题内部我们需要确定子树内深度，并且把特殊层数给截出来向下拆子问题做统计，与深度相关我们用 bfs 处理。

于是就做完了，考虑到这样做每个点最多跑一次，因此好好实现是线性的，应该不会被卡常。

啊我没有好好实现，害怕信息覆盖丢失或者不清空调一万年于是每次子问题都单独开 `map` 当桶用，所以变成了大常数 $O(n\log n)$。

卡卡就过了，后面忘了。码风被小熊猫篡改了。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
using namespace std;
long long qpow(long long a, long long b = mod - 2) {
	long long ans = 1;
	while (b) {
		if (b & 1)ans = ans * a % mod;
		b >>= 1;
		a = a * a % mod;
	}
	return ans;
}
int read() {
	int sum = 0, fish = 1;
	char c = getchar_unlocked();
	while ((c < '0' || c > '9') && c != '-')c = getchar_unlocked();
	if (c == '-')fish = -1, c = getchar_unlocked();
	while (c >= '0' && c <= '9')sum = sum * 10 + (c - '0'), c = getchar_unlocked();
	return sum * fish;
}
vector<int>ve[1000005];
bool vis[1000005];
bool lf[1000005];
bool flg[1000005];
void dfs(long long x, long long fa) {
	lf[x] = 1;
	for (int i = 0, l = ve[x].size(); i < l; i++)
		if (fa != ve[x][i]) {
			dfs(ve[x][i], x);
			lf[x] = 0;
			flg[x] |= lf[ve[x][i]];
		}
}
int dis[1000005];
long long dfs(int x) {
	vis[x] = 1;
	queue<int>q;
	q.push(x);
	vector<int>v;
	v.push_back(x);
	dis[x] = 1;
	unordered_map<signed, short>mp;
	unordered_map<signed, long long>p;
	int flc = -1;
	p[x] = 1;
	while (!q.empty()) {
		int x = q.front();
		q.pop();
		if (dis[x] == flc)break;
		int all = 0;
		for (int i = 0, l = ve[x].size(); i < l; i++) {
			if (vis[ve[x][i]])continue;
			all++;
			if (lf[ve[x][i]])continue;
			q.push(ve[x][i]);
			dis[ve[x][i]] = dis[x] + 1;
			v.push_back(ve[x][i]);
			mp[dis[ve[x][i]]] += flg[ve[x][i]];
			if (mp[dis[ve[x][i]]] > 1)flc = dis[ve[x][i]];
		}
		for (int i = 0, l = ve[x].size(); i < l; i++) {
			if (vis[ve[x][i]])continue;
			vis[ve[x][i]] = 1;
			p[ve[x][i]] = p[x] * qpow(all) % mod;
		}
	}
	long long ans = 0;
	if (flc == -1)return 0;
	for (int i : v)
		if (dis[i] == flc) {
			ans = (ans + p[i] * (dfs(i) +1) % mod) % mod;
		}
	return (ans) % mod;
}
signed main() {
	int n;
	n = read();
	for (int i = 1; i < n; i++) {
		int u, v;
		u = read(), v = read();
		ve[u].push_back(v);
		ve[v].push_back(u);
	}
	dfs(1, 0);
	printf("%lld", dfs(1));
	return 0;
}
// 当然，那对兽人夫妇不可能这么轻易被人抓住。
// 尽管被商人们团团包围，他们仍旧激烈抵抗。

// 然后，在危险的坡面上发生冲突的他们在这时不幸失足。

// 幸存的商人到了下面一看，却发现全员都已气绝身亡。
// 无辜的兽人夫妇跟著心怀不轨的商人们一同罹难。
```
