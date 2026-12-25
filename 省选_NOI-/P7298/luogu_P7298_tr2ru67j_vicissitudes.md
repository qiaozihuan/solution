## 暴力
暴力就是去跑周期，然后记录下第 $i$ 个位置跑一个周期能到达的位置集合为 $s_i$。发现跑完周期后还有一部分剩余。

我们不关心还剩多少时间，只用存下在剩余时间内能到达的位置集合为 $rest_i$。

一个周期一个周期的枚举，将得到的位置集合放进一个桶中，同时维护个数即可。

虽然说的是集合，但是开数组时间会优一些。

## 性质1
我们将 $i$ 号节点经过一个周期后的位置记为 $pos_i$，容易得到，如果将 $i$ 连一条指向 $pos_i$ 的边，则原图会形成若干个简单环。

~~做多了就熟悉了。~~
>证明：
>
>首先，对于每个点，他只有一个出度，也就是指向 $pos_i$ 的边。所以总共有 $n$ 个点， $n$ 条边。成若干颗基环树。
>
>其次，对于每个节点，他一定有一个入度，也就是一个周期后他的位置上一定有数。所以这些基环树无叶子节点。所以成一个环状。证毕。

## 优化
所以我们考虑在环上优化暴力的过程。

![](https://cdn.luogu.com.cn/upload/image_hosting/tfy7ov03.png)

如果是暴力，我们会把红箭头之间的 $s_i$ 全部放进桶中。清空桶，然后又把蓝箭头之间的 $s_i$ 放进来。我们发现区间长是定值，所以从红色到蓝色时， 只用删掉左边的红箭头的 $s_i$，加入右边蓝箭头的 $s_i$ 即可。

当然，上面忽略了 $rest$ 的情况。在统计答案前加入，统计答案后删掉即可。

注意，这是个**环**。

## 性质2
我们一直忽略了**维护桶的时间复杂度**，也许你在实现时可能发现一个一个的加数或减数，会不会有点暴力。其实时间复杂度是对的。

>证明：
对于一个操作 $a$ 和 $b$，我们会让 $a$ 和 $b$ 的位置集合的元素都加一。所以总的位置集合的元素个数为 $2 \times k$。所以我们在暴力维护桶时，最多会加 $2 \times k$ 次。

也就是总的时间复杂度为 $O(n + k)$。

丑陋的实现。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 10, mod = 1e9 + 7;
typedef long long ll;
int n, k;
ll m;
vector<int> s[N], rest[N], ss[N];
int pos[N];
int pos2[N];

int cnt;
int cir[N];
vector<int> cc[N];

int w[N];
void add(vector<int> vec, int &res) {
	for(int v : vec) {
		if(!w[v]) res ++;
		w[v] ++;
	}
}

void del(vector<int> vec, int &res) {
	for(int v : vec) {
		w[v] --;
		if(!w[v]) res --;
	}
}

void dfs(int u, int now) {
	if(cir[u]) return ;
	cir[u] = now;
	for(int v : s[u]) ss[now].push_back(v);
	cc[now].push_back(u);
	dfs(pos2[u], now);
}

int ans[N];

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> k >> m;
	for(int i = 1; i <= n; i ++) {
		s[i].push_back(i);
		pos[i] = i;
	}
	for(int i = 1; i <= k; i ++) {
		int a, b;
		cin >> a >> b;
		s[pos[a]].push_back(b);
		s[pos[b]].push_back(a);
		swap(pos[a], pos[b]);
		if(i == m % k) {
			for(int j = 1; j <= n; j ++) {
				rest[j] = s[j];
			}
		}
	}
	for(int j = 1; j <= n; j ++) {
		pos2[pos[j]] = j;
	}
	for(int i = 1; i <= n; i ++) {
		if(!cir[i]) {
			cnt ++;
			dfs(i, cnt);
		}
	}//找环 
	ll t = m / k;
	for(int i = 1; i <= cnt; i ++) {
		int res = 0;
		memset(w, 0, sizeof w);
		if(t >= cc[i].size()) {//可以走完整个圈 
			add(ss[i], res);
			for(int j = 0; j < cc[i].size(); j ++) {
				int num = cc[i][j];
				add(rest[num], res);
				ans[num] = res;
				del(rest[num], res);
			}
		} else if(t == 0) {//只能走剩下的 
			for(int j = 0; j < cc[i].size(); j ++) {
				int num = cc[i][j];
				add(rest[num], res);
				ans[num] = res;
				del(rest[num], res);
			}
		} else {//先走圈再走剩下的 
			for(int j = 0; j < t - 1; j ++) {
				int num = cc[i][j];
				add(s[num], res);
			}
			for(int j = 0; j < cc[i].size(); j ++) {
				int nxt = cc[i][(j + t) % cc[i].size()];
				int now = cc[i][(j + t - 1) % cc[i].size()];
				int num = cc[i][j];	
				add(s[now], res);
				add(rest[nxt], res);
				ans[num] = res;
				del(rest[nxt], res);
				del(s[num], res);
			}
		}
	}
	for(int i = 1; i <= n; i ++) {
		cout << ans[i] << "\n";
	}
	return 0;
}
```
