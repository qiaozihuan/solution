upd.2026.11.25 怎么就被 hack 了，修一下。

雷霆题目，怎么还会有这种分讨呢。

> 起因是[机房巨佬](https://www.luogu.com.cn/user/580628)找到了此题并开肝，然后找我进行讨论（本人贡献 eps）于是他继续完善代码；再然后他的代码炸了遂召唤我过来调试，经过一些激烈言语最终调完了此题。而此佬并不想写题解故由我代为总结。

题目大意是给出长为 $n$ 的一维棋盘和若干条状物体，删除 $q$ 个点将棋盘分割为若干区间，问在第几个点被删除后将不存在任何方案使得能将所有物品不重复地放置在棋盘上。

**注意：下文结构体类型的数组 $a$ 表示物品的长度（`a.l`）和数量（`a.t`），$b$ 表示删掉的点。**

:::info[Subtask 1：$q = 0$]

此时整个棋盘就是一段，计算所有物品长度之和 $ns$ 并判断其与 $n$ 的大小关系即可。

:::

:::info[Subtask 2-8：$q = 1$]

此时棋盘被分为两段区间，我们只需要判断它是否可行，而这相当于问能否将物品分为长分别不超过 $b_1 - 1$ 和 $n - b_1$ 的两部分，这就是多重背包的形式。

单调队列写起来比较麻烦，考虑简单粗暴的二进制拆分，再使用 bitset 优化一下就得到了 $\mathcal O(\frac {n \sum \log t} w)$ 的纯良复杂度，足以通过。

```cpp
bitset<2 * N> f;
f[0] = 1;
int as = 1;
for (int i = 1; i <= c; i ++){
    int u = 1;
    while (a[i].t >= u)
		f |= f << a[i].l * u, a[i].t -= u, u <<= 1;
	if (a[i].t)f |= f << a[i].t * a[i].l;
}for (int i = b[1] - 1; i; i --)
	if (f[i] && ns - i <= n - b[1]){as = -1;break;}
cout << as << '\n';
```

:::

:::info[Subtask 9-14：$c = 1$]

此时只有一种物品，显然只能顺着不断排下去，二分答案判断是否可行即可。

```cpp
bool check(int k){
	for (int i = 1; i <= k; i ++)d[i] = b[i];
	sort(d + 1, d + k + 1);
	int ll = unique(d + 1, d + k + 1) - d - 1, s = 0, lst = 0;
	for (int i = 1; i <= k; i ++)
		s += (d[i] - lst - 1) / a[1].l, lst = d[i];
	return s + (n - lst) / a[1].l < a[1].t;
}
```

:::

:::info[Subtask 15-20：$c = 2$]

此时有两种物品，仍然二分答案，考虑 dp。

记 $dp_{i, j}$ 表示第一种物品选 $i$ 个、第二种选 $j$ 个在棋盘上摆放，下一个物品至少应从哪里开始摆。那么它显然能够从 $dp_{i - 1, j}$ 和 $dp_{i, j - 1}$ 转移过来。具体地，记录每个位置所在段的右端点，暴力往后拓展。

```cpp
bool ck(int k){
    memset(ct, 0, sizeof(ct));
	int o = a[1].l, p = a[2].l, pre = n + 1;
	for (int i = 1; i <= k; i ++)ct[b[i]] = 1;
	for (int i = n; i + 1; i --){
		if (ct[i])pre = i;nxt[i] = pre;
	}for (int i = 0; i <= a[1].t; i ++)
		for (int j = 0; j <= a[2].t; j ++){
			if (!i && !j)continue;
			int x = (i ? dp[i - 1][j] : n + 2),
				y = (j ? dp[i][j - 1] : n + 2);
			while (x <= n && x + o - 1 >= nxt[x])x = nxt[x] + 1;
			while (y <= n && y + p - 1 >= nxt[y])y = nxt[y] + 1;
			dp[i][j] = min(x + o , y + p); 
			if (dp[i][j] > n + 1)return 0;
		}
	return dp[a[1].t][a[2].t] < n + 2;
}
```

由于每次拓展都由上次的位置往后找，故复杂度能够保证为近似 $\mathcal O(n ^ 2)$（$t$ 与 $n$ 同阶）。

如果你觉得这太劣了，可以提前预处理固定起点最近能跳到的点，如下：

```cpp
bool ck(int k){
	for (int i = 1; i <= n + 1; i ++)ct[i] = 0;
	int o = a[1].l, p = a[2].l, p1 = n + 1, p2 = n + 1;
	for (int i = 1; i <= k; i ++)ct[b[i]] = 1;
	t1[n + 1] = t2[n + 1] = n + 2, p1 = n + 1;
	for (int i = n; i + 1; i --){
		if (ct[i])p1 = p2 = i;
		t1[i] = i + o - 1 < p1 ? i : t1[i + 1],
		t2[i] = i + p - 1 < p2 ? i : t2[i + 1]; 
	}for (int i = 0; i <= a[1].t; i ++)
		for (int j = 0; j <= a[2].t; j ++){
			if (!i && !j)continue;
			int x = i ? t1[dp[i - 1][j]] : n + 2,
				y = j ? t2[dp[i][j - 1]] : n + 2;
			dp[i][j] = min(x + o , y + p); 
			if (dp[i][j] > n + 1)return 0;
		}
	return dp[a[1].t][a[2].t] < n + 2;
}
```

这是严格 $\mathcal O(n ^ 2)$ 的。

:::

:::success[code]

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;const int N = 2e5 + 5, M = 4005;
int t, n, c, q, ns, d[N], b[N], ct[M], f[N], nxt[M], dp[M][M];
struct S{int l, t;}a[N];bool cmp (S x, S y){return x.l < y.l;}
bool check(int k){
	for (int i = 1; i <= k; i ++)d[i] = b[i];
	sort(d + 1, d + k + 1);
	int ll = unique(d + 1, d + k + 1) - d - 1, s = 0, lst = 0;
	for (int i = 1; i <= k; i ++)
		s += (d[i] - lst - 1) / a[1].l, lst = d[i];
	return s + (n - lst) / a[1].l < a[1].t;
}bool ck(int k){memset(ct, 0, sizeof(ct));
	int o = a[1].l, p = a[2].l, pre = n + 1;
	for (int i = 1; i <= k; i ++)ct[b[i]] = 1;
	for (int i = n; i + 1; i --){
		if (ct[i])pre = i;nxt[i] = pre;
	}for (int i = 0; i <= a[1].t; i ++)
		for (int j = 0; j <= a[2].t; j ++){
			if (!i && !j)continue;
			int x = (i ? dp[i - 1][j] : n + 1),
				y = (j ? dp[i][j - 1] : n + 1);
			while (x <= n && x + o - 1 >= nxt[x])x = nxt[x] + 1;
			while (y <= n && y + p - 1 >= nxt[y])y = nxt[y] + 1;
			dp[i][j] = min(x + o , y + p); 
			if (dp[i][j] > n + 1)return 0;
		}
	return dp[a[1].t][a[2].t] < n + 2;
}signed main(){
	ios::sync_with_stdio(0),
	cin.tie(0), cin >> t, dp[0][0] = 1;
	while (t -- && cin >> n >> c >> q && !(ns = 0)){
		for (int i = 1; i <= c; i ++)
			cin >> a[i].l >> a[i].t, ns += a[i].l * a[i].t;
		sort(a + 1, a + c + 1, cmp);
		for (int i = 1; i <= q; i ++)cin >> b[i];
		if (ns > n){cout << "0\n";continue;}
		if (!q){cout << "-1\n";continue;}
		if (q < 2){bitset<2 * N> f;f[0] = 1;int as = 1;
			for (int i = 1; i <= c; i ++){
				int u = 1;while (a[i].t >= u)
					f |= f << a[i].l * u, a[i].t -= u, u <<= 1;
				if (a[i].t)f |= f << a[i].t * a[i].l;
			}for (int i = b[1] - 1; i; i --)
				if (f[i] && n - b[1] + i >= ns){as = -1;break;}
			cout << as << '\n';
		}else if (c < 2){
			if (!a[1].l){cout << "-1\n";continue;}
			int l = 1, r = q, ans = -1;
			while (l <= r){int mid = l + r >> 1;
				(check(mid) ? r = (ans = mid) - 1 : l = mid + 1);
			}cout << ans << '\n';
		}else{
			a[1].t = a[1].l ? a[1].t : 0,
			a[2].t = a[2].l ? a[2].t : 0;
			int l = 1, r = q, ans = -1;
			while (l <= r){int mid = l + r >> 1;
				(ck(mid) ? l = mid + 1 : r = (ans = mid) - 1);
			}cout << ans << '\n';
		}
	}return 0;
}
```

:::

~~怎么说也能卡过去吧~~
