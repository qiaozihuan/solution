### 思路：

大神题。

考虑递归，我们令 $p = \operatorname{dfs}(w, now)$ 表示此时已知下标 $\ge now$ 的所有值时最多用 $w$ 的价钱可以知道下标 $\ge p$ 的值；初始使用 $\operatorname{dfs}(P_0 - 1, n)$。

对于一个 $\operatorname{dfs}(w, now)$ 来说，首先调用 $\operatorname{transaction}(w)$，得到一个购买子序列 $A$（设 $st = A_0$），此时显然可以得到这个子序列的价值之和 $sum$，考虑这个子序列的平均数 $-1$，显然此时不可能买到 $st$（这里 $-1$ 是为了防止 $|A| = 1$ 时再次买到）。

然后考虑子问题用 $\operatorname{dfs}(\frac{sum - 1}{|A|}, now)$ 去更新现在的 $now$，此时考虑 $A$ 后面所有大于等于 $now$ 的位置，用 $sum$ 减去其的贡献，重新找平均数 $-1$ 的价格进行调用递归，不断逼近，直到 $now \le st$。

显然最终会先递归到 $st$ 等于 $n - 1$ 的情况（因为当 $|A| = 1$ 且 $st$ 不等于 $n - 1$ 时会使用 $P_{st} - 1$ 的价格去买，继续往下）；同理，这会始终保证 $cnt_i \le i$，因为对于一个 $st$，其递归的下一个 $st$ 一定比它小，所以对于一个 $i$ 来说，只有 $st \le i$ 的 $st$ 可能会买到它，且每个 $i$ 只会作为一次 $st$。

最后你已经求出了 $P$，补全 $i - cnt_i$ 次 $P_i$ 即可。

### 完整代码：

```cpp
#include <utility>
#include <vector>
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define fi first
#define se second
std::pair<std::vector<int>, long long> transaction(long long M);
const int N = 105;
ll val[N];
int cnt[N];
inline int dfs(ll w, int now){
	auto t = transaction(w);
	auto A = t.fi;
	ll r = t.se;
	w -= r;
	for(auto v : A)
	  ++cnt[v];
	while(A.back() >= now){
		w -= val[A.back()];
		A.pop_back();
	}
	while(A.front() + 1 < now){
		now = dfs((w - 1) / A.size(), now);
		while(A.back() >= now){
			w -= val[A.back()];
			A.pop_back();
		}
	}
	val[A.front()] = w;
	return A.front();
}
void buy_souvenirs(int N, long long P0){
	dfs(P0 - 1, N);
	for(int i = 1; i < N; ++i){
		while(cnt[i] < i){
			++cnt[i];
			transaction(val[i]);
		}
	}
}
```

**注意：这是在某交互大神帮助下完成的该题，并非独立做出。**
