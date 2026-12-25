感觉好像没人详细证明为什么这样贪心啊。

首先，先把所有数 $\oplus$，再 $+$ 一定更优。

原因是 $(a \oplus b) + c \ge (a + b) \oplus c$。

所以题意变成了：划分出 $k$ 个集合使每个集合中权值之与的和的最大值。

显然，我们应该优先考虑高位。

我们对高位情况分类讨论（以下用 $b$ 表示当前第 $b$ 位）。

:::info[高位全是 $1$]
请输入文本。

这里不管怎么分，对答案都有 $k \times 2^b$ 贡献。
:::

::::info[高位部分是 $1$，且 $1$ 个数 $\ge k$]
首先，这里贡献最大为 $(k - 1) \times 2^b$ 贡献，因为你一定要分一个 $0$。

而且，我们一定把 $0$ 分在同一组，才能取到最大贡献。

:::info[证明]
假设有一个 $0$ 分配在有 $1$ 的组，把他挪回 $0$ 组，会有 $2^b$ 的贡献。

而对于低位，他带来的损失最大为 $\sum_{b'=0}^{b-1}2^{b'} = 2^b-1$。

因此收益至少为 $1$。
:::
::::

::::info[高位部分是 $1$，且 $1$ 个数 $< k$]
首先，这里最多 $cnt \times 2^b$ 个贡献（$cnt$ 是 $1$ 的数量），要取到必须对每个 $1$ 单独分组。

而且，我们必须对每个 $1$ 单独分组，才能取到最大贡献。

:::info[证明]
考虑对于每一个 $i$，考虑把他额外开一组的贡献。

根据定义，这会有 $a_i$ 的贡献，因为他第 $b$ 位为 $1$，因此至少有 $2^b$ 的贡献。

而我们多分一组，就必然要把两组这一位为 $0$ 的合并。

合并后，两组的权值 $A + B$ 变成了 $A \oplus B$，减少了 $A \operatorname{or} B$，但是 $A \operatorname{or} B < 2^b$
:::

但是注意，我们这里把他们分开了，以后不会再拼起来，要计算全部贡献 $\sum a_i$，而不只是这一位 $(cnt - 1) \times 2^b$。
::::

代码：
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 1e6 + 16, LOGN = 29;

int n, k;

ll calc(const vector<int>&a, int k, int b) {
	if(b == -1)return 0;
	int bcnt = 0;
	for(int s : a) bcnt += s >> b & 1;
	if(bcnt < k) {
		ll ans = 0;
		vector<int>nxt;
		for(int s : a) {
			if(s >> b & 1)ans += s;
			else nxt.push_back(s);
		}
		return ans + calc(nxt, k - bcnt, b - 1);
	}
	if(bcnt == a.size()) {
		vector<int>nxt;
		for(int s : a) {
			nxt.push_back(s & ~(1 << b));
		}
		return 1LL * k * (1 << b) + calc(nxt, k, b - 1);
	}
	vector<int>nxt;
	int and0 = ~0;
	for(int s : a) {
		if(s >> b & 1)nxt.push_back(s & ~(1 << b));
		else and0 &= s;
	}
	nxt.push_back(and0);
	return (k - 1LL) * (1 << b) + calc(nxt, k, b - 1);
}

void solve(){
	cin >> n >> k;
	vector<int>a(n);
	for(int i = 0; i < n; i++) {
		cin >> a[i];
	}
	cout << calc(a, k, LOGN) << '\n';
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int T;
	for(cin >> T; T--; solve());
	return 0;
}
```
