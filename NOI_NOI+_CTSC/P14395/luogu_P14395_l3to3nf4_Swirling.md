随机化很好想的喵。

观察到如果我们确定了 $p_{a_i}$ 最大的位置，`Flip(i, j)` 的返回值就是 $a_j$。那么我们考虑找到这个最大的位置。

我们维护一个最大值侯选位置的集合 $S$，随机一个 $i \in S$，查询所有的 `Flip(i, j)`（$i \ne j$），其中当且仅当 $p_{a_j} \ge p_{a_i}$ 且 $i \ne j$ 的 $j$ 的返回值是 $a_i$，那么返回值序列的出现次数为奇数的值就是 $a_i$。

而因为第 $j$ 位的返回值是 $p_{a_i}$ 与 $p_{a_j}$ 的较小者，所以返回值为 $a_i$ 的所有位置都可以成为最大值，加入 $S'$，不断循环即可。

每次期望 $|S|$ 折半，故共 $\mathcal{O}(n \log n)$ 次操作，多交几遍运气好一点可以过（？）。

:::success[code]

可以记忆化增加胜率！

```cpp
#include <bits/stdc++.h>
#define pii std::pair< int, int >

int Flip(int I, int J);
void Answer(int I, int J, int X);

void Solve(int T, int N) {
    // 使用 Flip 查询牌面信息，并通过 Answer 报告每一对牌。
    std::random_device seed;
    std::mt19937 rnd(seed());
    std::vector< int > vt, A(N * 2), B(N * 2, -1), cnt(N);
    std::vector< pii > id(N);
	std::map< pii, int > mp;
	auto qry = [&](int u, int v) -> int {
		if (u > v) std::swap(u, v);
		if (mp[{u, v}]) return mp[{u, v}];
		else return mp[{u, v}] = Flip(u, v);
	};
    int u;
    for (int i = 0; i < N * 2; ++i) vt.push_back(i);
    while (vt.size() > 2) {
        u = vt[rnd() % (int)vt.size()];
        std::vector< int > n_vt;
        for (int i = 0; i < N; ++i) cnt[i] = 0;
        for (int v = 0; v < N * 2; ++v) if (u != v && B[v] == -1) {
            A[v] = qry(u, v);
            ++cnt[A[v]];
        }
        int tr_u = -1;
        for (int i = 0; i < N; ++i) if (cnt[i] & 1) tr_u = i;
        A[u] = tr_u;
		// std::cerr << u << " " << tr_u << "\n";
		// for (int i = 0; i < N * 2; ++i) 
		// 	std::cerr << A[i] << " ";
		// std::cerr << "\n";
		for (int i = 0; i < N * 2; ++i) if (A[i] != tr_u && B[i] == -1) B[i] = A[i];
        for (int i = 0; i < N * 2; ++i) if (A[i] == tr_u) n_vt.push_back(i);
        vt = n_vt;
    }
    for (int i = 0; i < N * 2; ++i) {
		if (B[i] == -1) B[i] = A[i];
		// std::cerr << B[i] << " \n"[i == N * 2 - 1];
        if (!id[B[i]].first) id[B[i]].first = i;
        else id[B[i]].second = i;
    }
    for (int i = 0; i < N; ++i) Answer(id[i].first, id[i].second, i);
}
```

:::
