先考虑 $P = 0$ 的时候怎样做。

首先不难发现如果我们要将 $A _ {l \sim r}$ 划分成一个子区间，必然需要满足该子区间内的元素互不相同、而且包含的元素排序后是连续的整数，例如 $[3, 5, 4]$；该条件等价于 $\max A _ {l \sim r} - \min A _ {l \sim r} = r - l$，因为 $A$ 是 $1 \sim N$ 的排列。

区间 dp，设 $f _ {l, r}$ 表示在 $P = 0$ 时，最多将 $A _ {l \sim r}$ 划分成多少个子区间，使得每个区间内部排序后整体的 $A _ {l \sim r}$ 有序且是一段连续整数；若 $A _ {l \sim r}$ 排序后不连续，则 $f _ {l, r} = 0$。

考虑维护 $lst _ i$ 表示目前满足 $[i, lst _ i]$ 符合连续条件的最大值，分两种情况。若当前的 $\min A _ {l \sim r} < \min A _ {l \sim lst _ l}$，必然需要将 $l, r$ 划为一整个块（即 $f _ {l, r} \gets 1$），否则不可能排序后有序，例如 $[5], [4]$ 不可能排序成有序而 $[5, 4]$ 才可以。另一种情况是 $\min A _ {l \sim r} = \min A _ {l \sim lst _ l}$（显然最小值不可能变大，因此只有变小和不变两种情况），此时两端的答案可以直接相加，即 $f _ {l, r} \gets f _ {l, lst _ l} + f _ {lst _ l + 1, r}$。可能有人会不理解为什么 $A _ {lst _ l + 1 \sim r}$ 也是满足值域连续的条件的，可以这样理解，由于最小值相同，所以 $A _ {l \sim lst _ l}$ 一定是 $A _ {l \sim r}$ 从最小值开始的连续区间，因此 $A _ {lst _ l + 1 \sim r}$ 一定是剩下的另一段连续区间。

:::success[这一段的代码]{open}
```cpp
for(int l = 1; l <= n; ++l)  {
	mn[l][l] = mx[l][l] = a[l], lst[l] = l, f[l][l] = 1;
	for(int r = l + 1; r <= n; ++r) {
		mn[l][r] = std::min(mn[l][r - 1], a[r]);
		mx[l][r] = std::max(mx[l][r - 1], a[r]);
	}
}
for(int len = 2; len <= n; ++len)
for(int l = 1; l + len - 1 <= n; ++l) {
	int r = l + len - 1; 
	if(mx[l][r] - mn[l][r] == r - l) {
		if(mn[l][r] < mn[l][lst[l]]) f[l][r] = 1;
		else f[l][r] = f[l][lst[l]] + f[lst[l] + 1][r];
		lst[l] = r;
	}
}
```
:::

实际上 $P = 2$ 或 $3$，我们分类讨论。令答案 $ans$ 初值为 $f _ {1, N}$。

#### 1. $P = 2$ 时：

$P = 2$ 时仅可能是一种情况，其形如 $[L, B _ 1, G, B _ 2, R]$。其中 $L, R$ 表示两端已经正确的固定区间，中间的 $G$ 表示不需要参与交换的区间，而 $B _ 1, B _ 2$ 表示要交换的两个区间。也就是说交换完后会变成 $[L, B _ 2, G, B _ 1, R]$。不妨定义 $L = [1, l _ 1 - 1], B _ 1 = [l _ 1, r _ 1], G = [r _ 1 + 1, l _ 2 - 1], B _ 2 = [l _ 2, r _ 2], R = [r _ 2 + 1, N]$，这里的区间指的是下标区间而非值域。显然其中一些区间需要满足一些要求，例如：

- 要么 $l _ 1 = 1$，要么 $f _ {1, l _ 1 - 1} \ne 0$ 且 $\min A _ {1 \sim l _ 1 - 1} = 1$；
- 要么 $r _ 2 = N$，要么 $f _ {r _ 2 + 1, N} \ne 0$ 且 $\max A _ {r _ 2 + 1 \sim N} = N$；
- $f _ {l _ 1, r _ 1} \cdot f _ {l _ 2, r _ 2} \ne 0$，$r _ 1 < l _ 2$;
- $l _ 1 = \min A _ {l _ 2 \sim r _ 2}$，$r _ 2 = \max A _ {l _ 1 \sim r _ 1}$。

不难发现若满足这些要求，则一定可以在 $P = 2$ 的条件下使 $A$ 有序。因此我们枚举 $l _ 1, r _ 1$，利用 $r _ 2 = \max A _ {l _ 1 \sim r _ 1}$ 求出 $r _ 2$ 并枚举 $l _ 2$。若 $l _ 1, r _ 1, l _ 2, r _ 2$ 全满足条件，则 $ans \gets \max(ans, f _ {1, l _ 1 - 1} + f _ {r _ 1 + 1, l _ 2 - 1} + f _ {r _ 2 + 1, N} + 2)$。

#### 2. $P = 3$ 时：

$P = 3$ 时更加麻烦，首先其交换之前的一般形式为 $[L, B _ 1, G _ 1, B _ 2, G _ 2, B _ 3, R]$，意义与 $P = 2$ 类似，其中 $B _ 1, B _ 2, B _ 3$ 是三个要被交换的区间。

不难发现交换后一定是 $[L, B _ {\pi _ 1}, G _ 1, B _ {\pi _ 2}, G _ 2, B _ {\pi _ 3}, R]$ 的形式，其中 $\pi$ 是一个 $1 \sim 3$ 的排列。进行分类讨论：

- 若 $\pi = (1, 2, 3)$，相当于不交换，略过；
- 若 $\pi = (1, 3, 2)$ 或 $(2, 1, 3)$ 或 $(3, 2, 1)$，可以发现此时存在一个块在原位不动，因此可以转化到 $P = 2$ 的情形。

我们主要处理剩下两种情形。类似 $P = 2$，令 $L = [1, l _ 1 - 1], B _ 1 = [l _ 1, r _ 1], G _ 1 = [r _ 1 + 1, l _ 2 - 1], B _ 2 = [l _ 2, r _ 2], G _ 2 = [r _ 2 + 1, l _ 3 - 1], B _ 3 = [l _ 3, r _ 3], R = [r _ 3 + 1, N]$。首先它们都满足以下的性质：

- 要么 $l _ 1 = 1$，要么 $f _ {1, l _ 1 - 1} \ne 0$ 且 $\min A _ {1 \sim l _ 1 - 1} = 1$；
- 要么 $r _ 3 = N$，要么 $f _ {r _ 3 + 1, N} \ne 0$ 且 $\max A _ {r _ 3 + 1 \sim N} = N$；
- $f _ {l _ 1, r _ 1} \cdot f _ {l _ 2, r _ 2} \cdot f _ {l _ 3, r _ 3} \ne 0$，$r _ 1 < l _ 2$，$r _ 2 < l _ 3$。

若 $\pi = (3, 1, 2)$，也就是说交换之后为 $[L, B _ 3, G _ 1, B _ 1, G _ 2, B _ 2, R]$。此时我们先枚举 $B _ 2$，求出 $r _ 3 = \max A _ {l _ 2 \sim r _ 2}$，随后枚举 $l _ 3$，根据值域连续的要求，我们可以得到条件：

- 要么 $l _ 3 = r _ 2 + 1$，要么 $f _ {r _ 2 + 1, l _ 3 - 1} \ne 0$ 且 $\min A _ {r _ 2 + 1 \sim l _ 3 - 1} = r _ 3 - l _ 3 + l _ 2 + 1$。

若满足，而可以求出 $l _ 1 = \min A _ {l _ 3 \sim r _ 3}$，并枚举 $r _ 1$，要求 $\max A _ {l _ 1 \sim r _ 1} = r _ 3 - l _ 3 + l _ 2$。最终若上述条件全满足，令 $ans \gets \max(ans, f _ {1, l _ 1 - 1} + f _ {r _ 1 + 1, l  _ 2 - 1} + f _ {r _ 2 + 1, l _ 3 - 1} + f _ {r _ 3 + 1, N} + 3)$。

对于 $\pi = (2, 3, 1)$，过程较类似：此时我们先枚举 $B _ 2$，求出 $l _ 1 = \min A _ {l _ 2 \sim r _ 2}$，随后枚举 $r _ 1$，根据值域连续的要求，我们可以得到条件：

- 要么 $r _ 1 = l _ 2 - 1$，要么 $f _ {r _ 1 + 1, l _ 2 - 1} \ne 0$ 且 $\max A _ {r _ 1 + 1 \sim l _ 2 - 1} = l _ 1 + r _ 2 - l _ 2 + 1$。

若满足，而可以求出 $r _ 3 = \max A _ {l _ 1 \sim r _ 1}$，并枚举 $l _ 3$，要求 $\max A _ {l _ 3 \sim r _ 3} = l _ 1 + r _ 2 - r _ 1$。最终若上述条件全满足，令 $ans \gets \max(ans, f _ {1, l _ 1 - 1} + f _ {r _ 1 + 1, l  _ 2 - 1} + f _ {r _ 2 + 1, l _ 3 - 1} + f _ {r _ 3 + 1, N} + 3)$。

我们终于讨论完了所有情况，随后输出 $ans$ 即可。

:::success[完整代码]
```cpp
#include<iostream>
#include<algorithm>
#include<cstring>

constexpr int N = 5000 + 5;

int n, p, a[N], mn[N][N], mx[N][N], lst[N], f[N][N], ans;

inline void P2() {
	for(int l1 = 1; l1 <= n; ++l1) for(int r1 = l1; r1 <= n; ++r1) {
		int r2 = mx[l1][r1]; if(!f[l1][r1]) continue;
		if(!(l1 == 1 || (f[1][l1 - 1] && mn[1][l1 - 1] == 1))) continue;		
		if(!(r2 == n || (f[r2 + 1][n] && mx[r2 + 1][n] == n))) continue;
		for(int l2 = r2; l2 > r1; --l2) if(f[l2][r2] && mn[l2][r2] == l1) {
			ans = std::max(ans, f[1][l1 - 1] + f[r1 + 1][l2 - 1] + f[r2 + 1][n] + 2);
		}
	}
}

inline void P3_1() {
	for(int l2 = 1; l2 <= n; ++l2) for(int r2 = l2; r2 <= n; ++r2) {
		int r3 = mx[l2][r2]; if(!f[l2][r2]) continue;
		if(!(r3 == n || (f[r3 + 1][n] && mx[r3 + 1][n] == n))) continue;
		for(int l3 = r3; l3 > r2; --l3) if(f[l3][r3]) {
			if(!(l3 == r2 + 1 || (f[r2 + 1][l3 - 1] && mn[r2 + 1][l3 - 1] == r3 - l3 + l2 + 1))) continue;
			int l1 = mn[l3][r3];
			if(!(l1 == 1 || (f[1][l1 - 1] && mn[1][l1 - 1] == 1))) continue;
			for(int r1 = l1; r1 < l2; ++r1) if(f[l1][r1] && mx[l1][r1] == r3 - l3 + l2) {
				ans = std::max(ans, f[1][l1 - 1] + f[r1 + 1][l2 - 1] + f[r2 + 1][l3 - 1] + f[r3 + 1][n] + 3);
			}
		}
	}
}

inline void P3_2() {
	for(int l2 = 1; l2 <= n; ++l2) for(int r2 = l2; r2 <= n; ++r2) {
		int l1 = mn[l2][r2]; if(!f[l2][r2]) continue;
		if(!(l1 == 1 || (f[1][l1 - 1] && mn[1][l1 - 1] == 1))) continue;
		for(int r1 = l1; r1 < l2; ++r1) if(f[l1][r1]) {
			if(!(r1 == l2 - 1 || (f[r1 + 1][l2 - 1] && mn[r1 + 1][l2 - 1] == l1 + r2 - l2 + 1))) continue;
			int r3 = mx[l1][r1];
			if(!(r3 == n || (f[r3 + 1][n] && mx[r3 + 1][n] == n))) continue;
			for(int l3 = r3; l3 > r2; --l3) if(f[l3][r3] && mn[l3][r3] == l1 + r2 - r1) {
				ans = std::max(ans, f[1][l1 - 1] + f[r1 + 1][l2 - 1] + f[r2 + 1][l3 - 1] + f[r3 + 1][n] + 3);
			}
		}
	}
}

inline void solve(int _) {
	std::cin >> n >> p;
	for(int i = 1; i <= n; ++i) std::cin >> a[i];
	for(int l = 1; l <= n; ++l)  {
		mn[l][l] = mx[l][l] = a[l], lst[l] = l, f[l][l] = 1;
		for(int r = l + 1; r <= n; ++r) {
			mn[l][r] = std::min(mn[l][r - 1], a[r]);
			mx[l][r] = std::max(mx[l][r - 1], a[r]);
		}
	}
	for(int len = 2; len <= n; ++len)
	for(int l = 1; l + len - 1 <= n; ++l) {
		int r = l + len - 1; 
		if(mx[l][r] - mn[l][r] == r - l) {
			if(mn[l][r] < mn[l][lst[l]]) f[l][r] = 1;
			else f[l][r] = f[l][lst[l]] + f[lst[l] + 1][r];
			lst[l] = r;
		}
	}
	ans = f[1][n]; P2(); if(p == 3) P3_1(), P3_2();
	std::cout << "Case #" << _ << ": " << ans << '\n';
	std::memset(f, 0, sizeof f);
}

int main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(0), std::cout.tie(0);
	
	int t; std::cin >> t;
	for(int  _ = 1; _ <= t; ++_) solve(_);
	
	return 0;
}
```
:::
