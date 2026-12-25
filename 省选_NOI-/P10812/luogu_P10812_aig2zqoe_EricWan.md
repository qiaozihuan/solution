考试时智障版使用的自己会的最高级的数据结构——树状数组，喜提 T 飞的 68 分。

歪解不扯了，直接讲正解。

我们发现除了向右一点一点移动是唯一向右移动的方法，然而向右移动是非常烦人的，不如开一维维护这个。

不管当前是什么样子，我们一定可以从这个状态转移到答案。

定义 $f_{i,j}$ 为走到 $i$ 后向后连续移动到 $j$ 而且不打算继续向后移动的方案数。

我们直接考虑主动转移。

+ 向前移动一格，转移到 $f_{i-1,j-1}$（要求 $i=j$）
+ 向后移动一格，与定义冲突，舍
+ 大跃进，对于所有 $k<i$ 且 $j\mod k=0$ 且 $l\in[k,i)$ 转移到 $f_{k,l}$。

初始状态只有 $f_{n,n}$ 是 $1$，其他都是 $0$，答案就是 $f_{1,1}$。

~~我们就可以快乐写代码了，芜湖~~

[没有任何优化，这样的裸 DP 是 42 分的，赛时亲试](https://www.luogu.com.cn/record/168934642)

我们发现对于所有转移，都是一段连续的区间，考虑优化，~~使用[树状数组等带 $\log$ 的方法优化是 68 分的](https://www.luogu.com.cn/record/168935734)~~。

之后我们用前缀和优化就可以 AC，这个 DP 可能我用文字说的不是很明白，各位大佬可以看代码。

```
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n, mod, dp[5005][5005], t[5005][5005];
vector<int> d[5005];
int query(int a, int x) {
    return t[a][x] = (t[a][x - 1] + t[a][x]) % mod;
}
void update(int a, int x, const int k) {
    t[a][x] += k;
}
signed main() {
	cin >> n >> mod;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= i; j++)
			if (i % j == 0)
				d[i].push_back(j);
	update(n, n, 1);
	for (int i = n; i >= 2; i--) {
		for (int j = i; j <= n; j++) {
			dp[i][j] = query(i, j);
			if (j == i) {
				update(i - 1, i - 1, dp[i][j]);
				update(i - 1, i, - dp[i][j]);
			}
			for (int k : d[j]) {
				if (k >= i) break;
				update(k, k, dp[i][j]);
				update(k, i, - dp[i][j]);
			}
		}
	}
	cout << (query(1, 1) + mod) % mod;
	return 0;
}
```

这样理论上复杂度大概是两亿，常数不大，但过了。
