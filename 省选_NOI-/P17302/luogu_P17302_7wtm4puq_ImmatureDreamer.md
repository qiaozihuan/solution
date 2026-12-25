注意到题面中有一句非常奇怪的话。

> 保证所有测试数据中 $n$ 和 $m$ 的总和均不超过 $5 \cdot 10^5$。

这启发我们将纪念品和优惠券看成同一种物品。由于优惠券的信息较多，我们将纪念品 $i$ 看作价格为 $a_i$，参数为 $0$，且强制购买的优惠券。$b_j \geq c_j$ 的优惠券没有作用，可以不考虑。

将所有优惠券一起考虑，我们肯定尽量想要 $c_j$ 被减完，也即尽量不出现有 $x < v$。发现如果将更小的 $b_j$ 与更小的 $c_j$ 相结合，能最小化总花费。

这里可以理解为，如果更小的 $b_j$ 与更大的 $c_j$ 相结合，则 $c_j$ 只能将价格减到 $0$，浪费了一部分。另一方面更大的 $b_j$ 只能被减少很小的一部分。所以我们将更小的 $b_j$ 与更小的 $c_j$ 相结合。

这样将加入纪念品后的 $b,c$ 数组分别升序排序，这样匹配关系就形成了若干个环。环中存在的优惠券就对应购买商品的优惠券选择路径。

![](https://cdn.luogu.com.cn/upload/image_hosting/e3llknt6.png)

由于优惠券相互的抵消关系，可以证明不存在商品的环代价一定为 $0$。

故排序后，答案为所有 $\max(b_j-c_j,0)$ 的和。

（开 `long long`！！）

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define ll long long

int n, m;

void solve(){
	cin >> n >> m;
	vector<int> a(n + 1), b(m + 1), c(m + 1);
	for(int i = 1; i <= n; ++ i)
		cin >> a[i];
	for(int i = 1; i <= m; ++ i)
		cin >> b[i];
	for(int i = 1; i <= m; ++ i)
		cin >> c[i];
	
	vector<int> p, v;
	for(int i = 1; i <= n; ++ i){
		p.push_back(a[i]);
		v.push_back(0);
	}
	for(int i = 1; i <= m; ++ i){
		if(b[i] >= c[i]) continue;
		p.push_back(b[i]);
		v.push_back(c[i]);
	}
	
	sort(p.begin(), p.end());
	sort(v.begin(), v.end());
	ll ans = 0;
	for(int i = 0; i < p.size(); ++ i){
		ans += max(p[i] - v[i], 0);
	}
	cout << ans << "\n";
}

signed main(){
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	
	int t;
	cin >> t;
	while(t --){
		solve();
	}
	
	return 0;
}
```
