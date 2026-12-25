招笑时限，300ms 还是开大了，随手 pq 写个可删堆直接过了。

考虑一个 $O(n^3)$ 的区间 dp，记 $f_{l,r}$ 表示把区间 $[l,r]$ 击杀的最小费用，考察区间内最大值 $S_p$ 被击杀时选择的子区间，此时一定恰好使用 $S_p$ 单位的力量，所以直接枚举区间起点即可转移：$f_{l,r}\gets f_{l,p-i}+f_{p+k-i+1,r}+S_p$，其中 $1\le i\le k$，$p$ 是区间内最大值的下标。当区间长度不足 $k$ 时 $f_{l,r}=S_p$。

观察上述 dp 过程，我们发现其实本质相当于把序列分成了若干个长度 $\le k$ 的小段，每段贡献其最大值。所以问题变为对每个前缀求出把他分成若干个长度 $\le k$ 的子段，最小化每段最大值之和。直接 dp。记 $g_i$ 表示前缀 $i$ 的答案，转移 naive：$g_i\gets g_{j}+\max_{t=j+1}^i a_t$，其中 $i-k\le j<i$，用于保证区间长度 $\le k$。显然可以对这长度为 $k$ 的区间跑单调队列优化转移，需要一个数据结构支持插入删除查询最小值，直接写个 pq 可删堆过了。复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 2.5e6 + 10;
const ull MOD = 1e9 + 7;
int n, m, A[N], q[N], fr, tl; LL F[N];

priority_queue<LL, vector<LL>, greater<LL> > pq, del;
void insert(LL x) { pq.push(x); }
void erase(LL x) { del.push(x); }
LL top() {
	while (!pq.empty() && !del.empty() && pq.top() == del.top()) 
		pq.pop(), del.pop();
	return (pq.empty() ? 1e18 : pq.top()); 
}

int solve(int N, int K, int S[]) {
	n = N, m = K;
	for (int i = 1; i <= n; i ++) A[i] = S[i - 1];
	F[0] = 0; ull Ans = 0; fr = 1, tl = 0;
	for (int i = 1; i <= n; i ++) {
		int t = fr;
		while (fr <= tl && q[fr] <= i - m) {
			if (fr != t) erase(F[q[fr - 1]] + A[q[fr]]);
			fr ++;
		}
		while (fr <= tl && A[q[tl]] <= A[i]) {
			if (tl != t) erase(F[q[tl - 1]] + A[q[tl]]);
			tl --;
		}
		if (fr <= tl && fr != t) erase(F[q[fr - 1]] + A[q[fr]]);
		q[fr - 1] = max(i - m, 0); q[++ tl] = i;
		if (fr < tl) insert(F[q[tl - 1]] + A[q[tl]]);
		F[i] = min(top(), F[q[fr - 1]] + A[q[fr]]); Ans = (Ans * 23 + F[i]) % MOD;
	} 
	return Ans;
}
```
