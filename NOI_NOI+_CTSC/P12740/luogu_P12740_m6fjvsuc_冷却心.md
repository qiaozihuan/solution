记 $b_i$ 为第 $i$ 对堆的石子数量总和。

容易发现最后结束游戏的一定是先手，所以我们求出先手的操作次数 $t$ 则总回合数是 $2t-1$。

显然先手每次一定取完一堆，后手会尽量平分一堆。对于只有一堆的简化情况，每次 $b_i$ 分为 $\lfloor b_i/2\rfloor$ 和 $\lceil b_i/2\rceil$ 两堆，先手取走后一堆，后者再次平分前一堆。考察二进制，等于每次去除 $b_i$ 的最后一位，先手操作次数为 $\lfloor \log_2 b_i \rfloor+2$。

但是更多对石子的情况并不尽相同，因为对一对石子做完上述过程后，下一手是后手，由于后手必须操作所以他会把某一对的 $(x,y)$ 破坏成 $(x-1,y+1)$，然后后手取走后者剩下前者再次平分。在这种情况下考察 $b_i$，发现他等于 $\lfloor(b_i-1)/2\rfloor$，在二进制下表现为把最后一段 $\texttt{10...0}$ 变为 $\texttt{01...1}$ 然后删去最后一位。

我们称前面直接平分的操作为 A，后面减一后平分的操作为 B。容易发现如果 $b_i$ 不是形如 $\texttt{1...10}$ 的话，两种操作的贡献一样，但是如果 $b_i$ 形如这样，那么用 A 操作更新需要 $l$ 步，而 B 操作每次会删除一个 1 只需要 $l-1$ 步，其中 $l$ 是 $b_i$ 的二进制长度。

根据前面的观察，可以总结：每个数贡献 $\lfloor \log_2 b_i \rfloor+2$ 或者 $\lfloor \log_2 b_i \rfloor+1$ 的操作次数，并且操作次数会少一当且仅当后手被迫做了 $c_i$ 次 B 操作，其中 $c_i$ 指的是该 $b_i$ 的前导 1 个数。

不妨先令操作次数是 $\sum(\lfloor \log_2 b_i \rfloor+1)$，再加上会多一次的堆数，先手希望最小化他，后手希望最大化他，这样我们就不用考虑 A 操作了，只用考虑 $c_i$。

对于 $c_i$，我们的游戏是这样的：先手每次清空一个 $c_i$，表示放弃这堆减一的机会，直接用 A 操作清空，使得操作次数加一；后手每次选择一个 $c_i>1$ 减一，表示被迫使用 B 操作，但是选择的 $c_i$ 不能等于 1，因为如果选择的 $c_i$ 是 1，就表示这个位置确实做了足够的 B 操作使得贡献少一，后者肯定不会自愿使得贡献减少。所以先后手每次一定选 $c_i$ 最大的操作，直到某次后手发现剩下的全部都是 $c_i=1$，退出游戏。

最后输出得到的操作次数 $t\times 2-1$ 得到答案。复杂度 1log。

```cpp
#include <bits/stdc++.h>
using ll = long long;
using uint = unsigned int;
using ull = unsigned long long;
using namespace std;
const int N = 2e5 + 10;
int n, A[N], cnt[N];

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n; int Ans = 0;
	for (int i = 1; i <= n; i ++) {
		cin >> A[i]; A[i] <<= 1;
		int t = 0;
		for (int j = 0; j < 31; j ++) if ((A[i] >> j) & 1) t = j;
		Ans += t;
		for (int j = t; j >= 0; j --) {
			if ((A[i] >> j) & 1) ++ cnt[i];
			else break;
		}
	}
	priority_queue<int> pq;
	for (int i = 1; i <= n; i ++) pq.push(cnt[i]);
	bool typ = false;
	while (!pq.empty()) {
		int u = pq.top(); pq.pop();
		if (!typ) ++ Ans;
		else {
			if (u == 1) break;
			else pq.push(u - 1);
		}
		typ ^= 1;
	}
	cout << Ans * 2 - 1 << "\n";
	return 0;
}
```
