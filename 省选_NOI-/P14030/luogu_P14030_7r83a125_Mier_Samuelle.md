### 特殊性质 B

贡献均为负，因此连的边越少越好，且要向尽可能大的 $a_i$ 连边。考虑每个节点都只向后缀 max 连边，记 $\text{suf}_i$ 为后缀 $[i,n]$ 的 max，则此时 $f(p)=\sum\limits_{i=2}^n \text{suf}_i$。容易证明，这是 $f(p)$ 的上界。

接下来要构造一组解来顶到这个上界。先找出所有后缀 max，并使所有不是后缀 max 的节点向后缀 max 连边。连完后会以后缀 max 为界，形成若干个连通块。以 $a=[-4,-1,-5,-3,-2]$ 为例，就是 $[-4,-1]$ 形成一个连通块，$[-5,-3,-2]$ 形成另一个连通块。

考虑这一步中 $p$ 应该怎么构造。我们不希望连通块之间产生多余的边，因此要让靠前的连通块的 $p_i$ 整体偏小。在上面的例子中，我们给 $[-4,-1]$ 分配 $1 \sim 2$，$[-5,-3,-2]$ 分配 $3 \sim 5$。在每个连通块内部，我们希望后缀 max 与前面的每个节点连边，且前面的节点之间不连边，将最小的 $p_i$ 分配给后缀 max，然后让前面的节点递增即可。在这个例子中，即 $p=[2,1,4,5,3]$。

然后还要把这些连通块拼在一起。我们希望每两个连通块间只连一条边，且这条边的负贡献尽可能小。观察可知，交换前一个连通块中最大的 $p_i$ 和后一个连通块中最小的 $p_i$，即可做到这一点。在这个例子中，即 $p=[3,1,4,5,2]$。不难发现，先前的所有性质都没有被破坏，且多出的一条边恰好连向后缀 max，可以顶到上界。

### 特殊性质 C

将正数和负数分开考虑。我们想要吃满正数的贡献，因此让所有正数的 $p_i$ 递减。我们不想要负数产生贡献，因此让所有负数的 $p_i$ 递增。同时，我们也不想让正数向负数连边，因此要让正数的 $p_i$ 整体偏小。这样构造之后，负数会向它后面的正数连边，因此是连通的。

然而这样有个问题，如果最后一个数是负数，则没有任何节点会向它连边，它也不会向任何节点连边，整个图就会不连通。我们希望用一条边将最后一个节点拼到前面的完整连通块上。仿照性质 B 的做法，交换 $p_n$ 和前面最大的 $p_i$ 即可，同样不会破坏任何性质。

### 正解

把两个特殊性质拼一下就是正解。你发现性质 C 和一般情况的唯一区别在于，一般情况下后面的负数可能不止一个。于是我们找到最靠后的一个非负数 $p_x$，对于 $[1,x]$，我们用性质 C 的构造方法，对于 $[x+1,n]$，我们用性质 B 的构造方法。注意让 $[1,x]$ 的 $p_i$ 整体偏小，以免产生多余的边。同样地，为了让这两部分连通，交换前面最大的 $p_i$ 和后面最小的 $p_i$ 即可。

构造出 $p$ 之后，用一棵树状数组算出 $f(p)$ 即可。做完了，复杂度 $O(n \log n)$。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAXN = 2e5 + 10;
const ll INF = 0x3f3f3f3f3f3f3f3f;
vector <int> id;
ll a[MAXN];
int p[MAXN], suf[MAXN], n;
struct Fenwick_tree{
	int v[MAXN];
	void init(){
		memset(v, 0, sizeof(v));
		return;
	}
	int lowbit(int x){
		return x & -x;
	}
	void update(int u, int x){
		while (u <= n){
			v[u] += x;
			u += lowbit(u);
		}
		return;
	}
	int query(int u){
		int res = 0;
		while (u){
			res += v[u];
			u -= lowbit(u);
		}
		return res;
	}
}tr;
void solve(){
	cin >> n;
	for (int i = 1; i <= n; i++){
		cin >> a[i];
	}
	int pos = 0;
	for (int i = n; i >= 1; i--){
		if (a[i] >= 0){
			pos = i;
			break;
		}
	}
	id.clear();
	suf[n] = n;
	id.push_back(n);
	int cnt = 2;
	for (int i = n - 1; i >= pos + 1; i--){
		if (a[i] >= a[suf[i + 1]]){
			suf[i] = i;
			id.push_back(i);
			cnt++;
		}
		else{
			suf[i] = suf[i + 1];
		}
	}
	id.push_back(pos);
	int k = n, last = 0;
	for (int i = 0; i < cnt - 1; i++){
		for (int j = id[i] - 1; j >= id[i + 1] + 1; j--){
			p[j] = k--;
		}
		p[id[i]] = k--;
		if (id[i] > id[i + 1] + 1){
			last = id[i] - 1;
		}
		else{
			last = id[i];
		}
		if (i > 0){
			swap(p[last], p[id[i - 1]]);
		}
	}
	k = 1;
	for (int i = pos; i >= 1; i--){
		if (a[i] >= 0){
			p[i] = k++;
		}
	}
	last = 0;
	for (int i = 1; i <= pos; i++){
		if (a[i] < 0){
			p[i] = k++;
			last = i;
		}
	}
	if (pos && pos != n){
		if (last){
			swap(p[last], p[id[cnt - 2]]);
		}
		else{
			swap(p[1], p[id[cnt - 2]]);
		}
	}
	tr.init();
	ll ans = 0;
	for (int i = 1; i <= n; i++){
		ans += (tr.query(n) - tr.query(p[i] - 1)) * a[i];
		tr.update(p[i], 1);
	}
	cout << ans << "\n";
	for (int i = 1; i <= n; i++){
		cout << p[i] << " ";
	}
	cout << "\n";
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin >> t;
	while (t--){
		solve();
	}
	return 0;
}
```

:::
