竞选最搞笑，常数最大的写法。

考虑一下判定，令 $t_i$ 为 $i$ 能往右跳到最远的点，最优的肯定是一直跳最远的；次优是中间跳了一次 $t_i - 1$的最优解。如果大于两种最短路径：

1. 是中间跳了一次 $t_i - 1$的次优解。

2. 有跳一次 $t_i - 2$ 的最优解。

直接记录以上的值为 $\mathrm{mx}_{0,1,2,3}$。最终答案是$\sum \max(0, mx_1 - \max(mx_0, mx_2, mx_3))$，注意这里的 $mx_0$ 是花费最短路减一次能跳到最远的地方。我们先跳 $\mathrm{mx}_{1,2,3}$，统计答案后，用 $mx_0$ 更新 $\mathrm{mx}_{1,2,3}$，最后跳 $mx_0$，是比较简单的写法。

你会了 $O(n^2)$，然后发现直接记忆化通过了大样例。为什么呢？$mx_0-mx_1$ 只有 $0, 1$ 两种可能，$mx_0-mx_3$ 只有 $0，1，2$ 三种可能，$mx_1$ 要么是 $-1$，要么是 $mx_0,mx_0-1,mx_0-2$ 三种可能。所以是线性的。

::::success[被卡常的记忆化代码：]
```cpp
int n, d;
int a[N];
int jp[N];
inline void solve(){
	n = read(), d = read();
	up(1, n, i) a[i] = read();
	for(int i = 1, j = 1; i <= n; i++){
		while(j < n && a[j + 1] - a[i] <= d) j++;
		jp[i] = j;
	}
	unordered_map<int, int> mp;
    mp.reserve(18 * n);
	auto get = [&](array<int, 4> mx){
		return ((((mx[0] + 1) << 24 | (mx[2] + 1)) << 3) | (mx[0] - mx[1])) << 3 | (mx[0] - mx[3]);
	};
	auto cal = [&](auto &&self, array<int, 4> mx) -> int {
		if(jp[mx[0]] == mx[0]) return 0;
		auto hs = get(mx);
		if(mp.count(hs)) return mp[hs];
		int &ans = mp[hs];
		up(1, 3, i) if(~mx[i]) mx[i] = jp[mx[i]];
		ans += max(0, mx[1] - max({mx[0], mx[2], mx[3]}));
		int to = jp[mx[0]] - 1;
		if(to >= mx[1]) mx[2] = mx[1], mx[1] = to;
		else if(to > mx[2]) mx[2] = to;
		to--;
        ckmax(mx[3], to);
        mx[0] = jp[mx[0]];
		ans += self(self, mx);
		return ans;
	};
	int ans = 0;
	dn(n, 1, i){
		array<int, 4> mx = {i, -1, -1, -1};
		int to = jp[mx[0]] - 1;
		if(to >= mx[1]) mx[2] = mx[1], mx[1] = to;
		else if(to > mx[2]) mx[2] = to;
		to--;
        ckmax(mx[3], to);
        mx[0] = jp[mx[0]];
		ans += cal(cal, mx);
	}
	writeln(ans);
}
```

::::

当然可以直接 dp。让 ds 写了一发跑了 400+ms。
