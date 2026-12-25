You can view the [English version](https://www.luogu.com/article/ggbqd4jm/) of this solution.

> 参考了 [this](https://www.luogu.com/article/v58iq4p8)。

我第一眼看这题的时候，首先想到了通过求 $\sum a_i$ 再推导的方式，然后发现当 $n>3$ 时没前途了。

不妨令序列单调不减，即 $a_i\le a_{i+1}$。

把这些和列出来：

$$
\begin{array}{}
a_1+a_2 & a_1+a_3 & a_1+a_4 & \cdots & a_1+a_n \\
 & a_2+a_3 & a_2+a_4 & \cdots & a_2+a_n \\
 & & a_3+a_4 & \cdots & a_3+a_n \\
 & & & \ddots & \vdots \\
 & & & & a_{n-1}+a_n
\end{array}
$$

显然的，有 $a_1+a_2$ 是其中最小的。于是，当知道 $a_1$ 时能确定 $a_2$。我们在表中删去第 $1$ 列，此时又有 $a_1+a_3$ 是最小的，那便可以确定 $a_3$。以此类推，我们仅需知道 $a_1$ 便可推出完整序列。用 multiset 维护之，复杂度 $\mathcal{O}(n^2\log n)$。

问题转化为如何确定 $a_1$。

一种显然的方法是枚举 $1\le a_1\le\lfloor\frac{a_1+a_2}2\rfloor$。这么做复杂度为 $\mathcal{O}(V\cdot n^2\log n)$，可通过 [P1286](/problem/P1286)。

考虑最开始的思路，当 $n=3$ 时我们是可以简单的通过求和再推导算出完整序列。而 $a_1+a_2$ 为最小值，$a_1+a_3$ 为次小值，仅有 $a_2+a_3$ 不确定。不难发现，其一定为前 $n$ 小的，这是由于只有表中第一行可能比它小。于是枚举即可。

复杂度 $\mathcal{O}(n^3\log n)$。

---

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
const int N = 1e5 + 5;
int n, m, b[N]; vector<int> a;
vector<vector<int>> ans;
multiset<int> s;
void work() {
	s.clear();
	for(int i = 1; i <= m; i++) s.insert(b[i]); // cout<<"insert "<<b[i]<<endl;
	// for(int i : s) cout<<i<<" "; cout<<endl;
	for(int i = 1; i <= n; i++) {
		// cout<<i<<" qwq"<<endl;
		for(int j = 0; j < i - 2; j++) {
			// cout<<i - 2<<" & "<<j<<endl;
			if(!s.count(a[i - 2] + a[j])) return;
			s.extract(a[i - 2] + a[j]); // cout<<"erase "<<a[i - 2] + a[j]<<endl;
		}
		if(i <= 3) continue;
		// for(int j : s) cout<<j<<" "; cout<<endl;
		int k = *s.begin(), t = k - a.front();
		// cout<<t<<endl;
		if(t <= 0 || t < a.back()) return;
		a.push_back(t);
	}
	ans.push_back(a);
}
signed main() {
	cin>>n; m = n * (n - 1) / 2;
	for(int i = 1; i <= m; i++) cin>>b[i];
	sort(b + 1, b + m + 1);
	int x = b[1], y = b[2], z = b[3];
	for(int i = 3; i <= n; i++, z = b[i]) {
		int t = (x + y + z) / 2; a = {t - z, t - y, t - x};
		if(a.front() <= 0) continue;
		// cout<<"a = {"<<a[0]<<", "<<a[1]<<", "<<a[2]<<"}"<<endl;
		work();
	}
	sort(ans.begin(), ans.end(), greater<vector<int>>());
	ans.erase(unique(ans.begin(), ans.end()), ans.end());
	cout<<ans.size()<<endl;
	for(auto i : ans) {
		for(auto j : i) cout<<j<<" ";
		cout<<endl;
	}
}
```
