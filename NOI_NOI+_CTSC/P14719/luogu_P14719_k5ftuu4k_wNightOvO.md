### [P14719 (RMI 2025) Cheap AI](https://www.luogu.com.cn/problem/P14719)

给定一个字符串 $s$ 和一个整数 $k$，你可以构造一个长度不超过 $k$ 的字符串 $t$，你可以进行若干次操作，每一次选择一个 $s$ 中的字串使得其与 $t$ 相同，然后把这个字串替换成 `#`，求最后 $s$ 的最小长度，注意 $t$ 字符串只能构造一次。保证 $1\le k\le |s|\le 2\times 10^5$。

下文假设 $n$ 和 $k$ 同阶。

朴素做法是枚举 $t$ 的左右端点然后再替换，替换的时候从左到右依次贪心地区替换，这样地时间复杂度是 $O(n^3)$。

考虑枚举 $m=|t|$，问题转换为最多有多少个长度为 $m$ 且互不相交的子串，记答案为 $f[m]$，用哈希表维护每个长度为 $m$ 的子串和其最后出现的位置，如果位置有交则抛弃后面的，则最终的答案为 $\min_{1\le m\le k}(n-(m-1)f[m])$。时间复杂度 $O(n^2)$ 带哈希表的大常数。

接下来我们挖掘一下 $f[m]$ 的性质，首先 $f[m] \le \lfloor \frac{n}{m} \rfloor$ 是显然正确的，记 $S = \{f[1],f[2],\cdots,f[k]\}$，则 $S$ 中本质不同的元素一共有 $O(\sqrt{n\log n})$ 个，简单证明一下，$\sum_{1\le i\le k} f[i] \le \sum_{1\le i\le k} \lfloor \frac{n}{i}\rfloor \le O(n\log n)$，则本质不同的 $f[i]$ 就有 $O(\sqrt{n\log n})$ 个。实际上，还有 $f[m] \ge f[m+1]$，即 $f[i]$ 单调不升，对于 $f[1]\sim f[\sqrt{n}]$ 一共有 $O(\sqrt{n})$ 个本质不同的 $f[i]$，对于 $f[\sqrt{n}]\sim f[n]$ 有 $f[i] \le \sqrt{n}$，故也有 $O(\sqrt{n})$ 个本质不同的 $f[i]$，所以 $S$ 中本质不同的元素个数为 $O(\sqrt{n})$ 的。

推出这个性质之后，可以像数论分块那样，对于本质相同的 $f[i]$ 确定左端点，找到右端点，因为 $f[i]$ 具有单调性，直接二分即可，一共有 $O(\sqrt{n})$ 个本质不同的段，时间复杂度 $O(n\sqrt{n}\log n)$。

但是用哈希表的话常数非常大，这里可以用后缀数组优化，我们可以利用 $height$ 数组，$O(n)$ 预处理出在 $height$ 上所有值都 $\ge m$ 的连续段，每个连续段都有一个相同的长度为 $m$ 的前缀，用这一段的开头下标作为这一个前缀的关键字，这样就可以用数组代替掉哈希表了，常数快了很多~~虽然还是过不去~~。~~虽然但是卡时可以过去~~。

```cpp
int n, k;
string s;

int sa[MAX_N], rk[MAX_N], cnt[MAX_N], y[MAX_N*2], height[MAX_N];

inline void SA () {
	int m = 27;
	for(int i = 1; i <= n; i ++) rk[i] = s.at(i-1) - 'a' + 1;
	for(int i = 1; i <= m; i ++) cnt[i] = 0;
	for(int i = 1; i <= n; i ++) ++ cnt[rk[i]];
	for(int i = 2; i <= m; i ++) cnt[i] += cnt[i-1];
	for(int i = n; i >= 1; i --) sa[cnt[rk[i]] --] = i;
	for(int w = 1; w <= n; w <<= 1) {
		int num = 0;
		for(int i = n-w+1; i <= n; i ++) y[++ num] = i;
		for(int i = 1; i <= n; i ++) if(sa[i] > w) y[++ num] = sa[i] - w;
		for(int i = 1; i <= m; i ++) cnt[i] = 0;
		for(int i = 1; i <= n; i ++) ++ cnt[rk[i]];
		for(int i = 2; i <= m; i ++) cnt[i] += cnt[i-1];
		for(int i = n; i >= 1; i --) sa[cnt[rk[y[i]]] --] = y[i];
		for(int i = 1; i <= n; i ++) y[i] = rk[i];
		num = 1;
		rk[sa[1]] = 1;
		for(int i = 2; i <= n; i ++) {
			if(y[sa[i]] != y[sa[i-1]] || y[sa[i]+w] != y[sa[i-1]+w]) ++ num;
			rk[sa[i]] = num;
		}
		if(num == n) break;
		m = num;
	}
	for(int i = 1, k = 0; i <= n; i ++) {
		if(k > 0) -- k;
		if(rk[i] == 1) {
			height[rk[i]] = k = 0;
			continue;
		}
		while(i+k-1 < n && sa[rk[i]-1]+k-1 < n && s.at(i+k-1) == s.at(sa[rk[i]-1]+k-1)) ++ k;
		height[rk[i]] = k;
	}
}

int hs[MAX_N], t[MAX_N], lst[MAX_N], ff[MAX_N];

inline int f (int m) {
	for(int i = 1, bh; i <= n; i ++) {
		bh = sa[i];
		hs[sa[i]] = bh;
		while(i < n && height[i+1] >= m) {
			++ i;
			hs[sa[i]] = bh;
		}
	}
	for(int i = 1; i <= n; i ++) {
		t[i] = lst[i] = 0;
	}
	int ans = 0;
	for(int i = 1; i <= n; i ++) {
		if(lst[hs[i]] == 0 || i - lst[hs[i]] >= m) {
			lst[hs[i]] = i;
			++ t[hs[i]];
			if(t[hs[i]] > ans) ans = t[hs[i]];
		}
	}
	return ans;
}

int run () {
	n = s.size();
	SA();
	int ans = n-k+1;
	for(int l = 1, L, R, mid, fl; l <= k; l = L + 1) {
		if(2 * l > n) break;
		L = l, R = k;
		fl = f(l);
		while(L < R) {
			mid = (L + R + 1) >> 1;
			if(ff[mid] == 0) ff[mid] = f(mid);
			if(ff[mid] >= fl) L = mid;
			else R = mid-1;
		}
		ans = min(ans, n - fl * (L - 1));
	}
	return ans;
}

int solve(int K, std::string S) {
	s = S;
	k = K;
	return run();
}

int main () {
	cin >> k >> s;
	printf("%d\n",run());
	return 0;
}
```

我们需要一个正大光明的方法通过这一道题。

我们可以发现瓶颈在于二分右端点，会导致复杂度多一个 $O(\log n)$，回顾一下证明本质不同的 $f[i]$ 的个数为 $O(\sqrt{n})$ 的过程，对于 $f[1]\sim f[\sqrt{n}]$ 可以跑暴力，不用二分，后面主要是利用了 $f[\sqrt{n}]\sim f[n]$ 的取值不超过 $\sqrt{n}$，这一部分有没有可能优化呢？考虑分治，对于一段连续的区间 $[l,r]$，如果左右端点的 $f[l]=f[r]$，则终止分治，否则继续向左右两边分治找答案，每分治一次代表左右端点有不同的值，而一共只有 $O(\sqrt{n})$ 个不同的值，故时间复杂度 $O(n\sqrt{n})$。

```cpp
int n, k;
string s;

int sa[MAX_N], rk[MAX_N], cnt[MAX_N], y[MAX_N*2], height[MAX_N];

inline void SA () {
	int m = 27;
	for(int i = 1; i <= n; i ++) rk[i] = s.at(i-1) - 'a' + 1;
	for(int i = 1; i <= m; i ++) cnt[i] = 0;
	for(int i = 1; i <= n; i ++) ++ cnt[rk[i]];
	for(int i = 2; i <= m; i ++) cnt[i] += cnt[i-1];
	for(int i = n; i >= 1; i --) sa[cnt[rk[i]] --] = i;
	for(int w = 1; w <= n; w <<= 1) {
		int num = 0;
		for(int i = n-w+1; i <= n; i ++) y[++ num] = i;
		for(int i = 1; i <= n; i ++) if(sa[i] > w) y[++ num] = sa[i] - w;
		for(int i = 1; i <= m; i ++) cnt[i] = 0;
		for(int i = 1; i <= n; i ++) ++ cnt[rk[i]];
		for(int i = 2; i <= m; i ++) cnt[i] += cnt[i-1];
		for(int i = n; i >= 1; i --) sa[cnt[rk[y[i]]] --] = y[i];
		for(int i = 1; i <= n; i ++) y[i] = rk[i];
		num = 1;
		rk[sa[1]] = 1;
		for(int i = 2; i <= n; i ++) {
			if(y[sa[i]] != y[sa[i-1]] || y[sa[i]+w] != y[sa[i-1]+w]) ++ num;
			rk[sa[i]] = num;
		}
		if(num == n) break;
		m = num;
	}
	for(int i = 1, k = 0; i <= n; i ++) {
		if(k > 0) -- k;
		if(rk[i] == 1) {
			height[rk[i]] = k = 0;
			continue;
		}
		while(i+k-1 < n && sa[rk[i]-1]+k-1 < n && s.at(i+k-1) == s.at(sa[rk[i]-1]+k-1)) ++ k;
		height[rk[i]] = k;
	}
}

int hs[MAX_N], t[MAX_N], lst[MAX_N];

inline int f (int m) {
	for(int i = 1, bh; i <= n; i ++) {
		bh = sa[i];
		hs[sa[i]] = bh;
		while(i < n && height[i+1] >= m) {
			++ i;
			hs[sa[i]] = bh;
		}
	}
	for(int i = 1; i <= n; i ++) {
		t[i] = lst[i] = 0;
	}
	int ans = 0;
	for(int i = 1; i <= n; i ++) {
		if(lst[hs[i]] == 0 || i - lst[hs[i]] >= m) {
			lst[hs[i]] = i;
			++ t[hs[i]];
			if(t[hs[i]] > ans) ans = t[hs[i]];
		}
	}
	return ans;
}

int solve_sqrt (int l, int r) {
	if(l > r) return n;
	int fl, fr, ans;
	fl = f(l);
	if(l == r) fr = 0;
	else fr = f(r);
	ans = min(n-fl*(l-1), n-fr*(r-1));
	if(fl == fr) return ans;
	int mid = (l+r)>>1;
	return min(ans, min(solve_sqrt(l+1, mid), solve_sqrt(mid+1, r-1)));
}

int run () {
	n = s.size();
	SA();
	return solve_sqrt(1, k);
}

int solve(int K, std::string S) {
	s = S;
	k = K;
	return run();
}

int main () {
	cin >> k >> s;
	printf("%d\n",run());
	return 0;
}
```
