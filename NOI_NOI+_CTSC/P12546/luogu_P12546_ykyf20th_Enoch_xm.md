本文是学习 [FFTotoro 的题解](FFTotoro) 后，产生的总结文本。感谢原作者。

感觉是很牛的题，从 $O(\mathrm{poly} \, n)$ 一步步优化到 $O(n \log n)$。

## 题意

给定长为 $n$ 的序列 $a$，询问能否通过重排，使序列 $a$ 形成一个下凸包。

## 题解

题目的限制 $a_{i+1} - a_{i} \le a_{i} - a_{i-1}$，描述的是一个下凸的凸包序列。容易想到一个 trival 的想法，凸包最底端是原序列的最小值，由凸性保证，从底端做双指针，存在一种顺序使指针升序遍历序列。

我们可以将 $a$ 从小到大排序，模拟这个过程，相当于维护一个双端队列，观察到只需要记录最左侧和最右侧两个数的下标，做可行性 DP，时间复杂度 $O\left(n^4 \right)$。

我们用 $(i,j,y,x)$ 表示双端队列 $(i,j,...,y,x)$ 的状态，中间的省略号里有什么我们并不在意。设 $f_{i,j,y,x}$ 表示队列 $(i,j,y,x)$ 是否可行，初始状态由 $(1,0,0,1)$ 表示，$f_{1, 0, 0, 1}= \mathrm{true}$。

```cpp
f[1][0][0][1] = true;
// f_{i, j, y, x} : 维护两侧(i, j, ... y, x)

auto check = [](ll i, ll j, ll k) { return i == 0 || k == 0 || a[i] - a[j] >= a[j] - a[k]; };

for(int i = 1; i < n; i++) for(int j = 0; j < i; j++) {
	for(int x = 1; x < n; x++) for(int y = 0; y < x; y++) {
		ll nxt = max(i, x) + 1;
		bool fv = f[i][j][y][x];
		if(check(nxt, i, j)) f[nxt][i][y][x] = f[nxt][i][y][x] | fv;
		if(check(y, x, nxt)) f[i][j][x][nxt] = f[i][j][x][nxt] | fv;
	}
}
```

我们钦定，最大的端点 $i$ 在左侧，我们考虑 $i-1$ 的位置有两种：$(i, ?, ?, i-1),(i, i-1, ?,?)$

我们设 $f_{0, i,x,y}$ 表示第一种情况，$f_{1, i,x,y}$ 表示第二种情况，初始状态 $(1,0,0,1)$ 现在表示为 $f_{1,1,0,1}=\mathrm{true}$。

时间复杂度 $O \left (n^3 \right )$。

```cpp
// (1, 0, 0, 1) -> f_{1, 0, 1, 1}
f[1][1][0][1] = true;

// f_{0/1, i, j, k}
// 0: i - 1 与 i 异侧, (i, j, k, i - 1)
// 1: i - 1 与 i 同侧, (i, i - 1, j, k)

auto check = [](ll i, ll j, ll k) { return k == 0 || i == 0 || a[i] - a[j] >= a[j] - a[k]; };

for(int i = 1; i < n; i++) for(int j = 0; j <= i; j++) for(int k = 0; k <= i; k++) {
	// 0: i - 1 与 i 异侧, (i, j, k, i - 1)
	if(f[0][i][j][k]) {
		if(check(i + 1, i, j)) f[1][i + 1][k][i - 1] = true;
		if(check(k, i - 1, i + 1)) f[0][i + 1][i - 1][j] = true;
	}
	// 1: i - 1 与 i 同侧, (i, i - 1, j, k)
	if(f[1][i][j][k]) {
		if(check(i + 1, i, i - 1)) f[1][i + 1][j][k] = true;
		if(check(j, k, i + 1)) f[0][i + 1][k][i - 1] = true;
	}
}
```

可行性 DP 可以考虑换维变成最优化 DP，把其中一维的下标换到答案上。令状态 $k'=\mathrm{true}$ 能转移到的状态集合为 $S$，状态 $k=\mathrm{true}$ 能转移到的状态集合为 $T$。若 $S \subseteq T$，就称状态 $k$ 支配了其余状态 $k'$，于是我们就只用记录最强、限制最宽松的支配状态 $k$。

具体到本题，设 $k$ 是最大的满足 $(x, y, z, k)=\mathrm{true}$ 的下标，该状态比状态 $(x,y,z,k')=\mathrm{true}(k'<k)$ 的限制都要宽松，对于 $(x, y, ..., k,z)$ 同理。

设 $y=f'_{0/1,i,x}$ 表示上面定义的 $f$，满足 $f_{0/1,i,x,y}=\mathrm{true}$ 的最大 $y$。

时间复杂度 $O \left (n^2 \right )$，现在已经很接近正解了。

```cpp
f[1][1][0] = 1;

// f_{0/1, i, j}=k
// 0: i - 1 与 i 异侧, 最大的满足 (i, j, k, i - 1)=true 的 k
// 1: i - 1 与 i 同侧, 最大的满足 (i, i - 1, j, k)=true 的 k

auto check = [](ll i, ll j, ll k) { return k == 0 || i == 0 || a[i] - a[j] >= a[j] - a[k]; };

for(int i = 1; i < n; i++) for(int j = 0; j <= i; j++) {
	if(f[0][i][j]) {
		ll k = f[0][i][j];
		if(check(i + 1, i, j)) chkmax(f[1][i + 1][k], i - 1);
		if(check(k, i - 1, i + 1)) chkmax(f[0][i + 1][i - 1], j);
	}
	if(f[1][i][j]) {
		ll k = f[1][i][j];
		if(check(i + 1, i, i - 1)) chkmax(f[1][i + 1][j], k);
		if(check(j, k, i + 1)) chkmax(f[0][i + 1][k], i - 1);
	}
}
```

我们考虑 $i$ 与 $i-1$ 异侧的情况，状态中必然有一个位置是 $i-2$，形如 $(i, i-2, ?, i-1), (i, ?, i-2, i-1)$，这部分可以用刚才的方法优化到 $O(n)$。下文异侧称为 $f$，同侧称为 $g$。$f_{i,0}$ 表示支配状态 $(i, i-2, f_{i,0}, i - 1)$，$f_{i,1}$ 表示支配状态 $(i, f_{i,1}, i-2, i - 1)$，$g$ 的设计我们还不清楚，暂时用 $g_{i}$ 表示第 $i$ 轮的所有状态。

我们单独看同侧的 $(i, i- 1, x, y)$，有哪些转移情况：

若 $a_{i+1}-a_{i}\ge a_{i}-a_{i-1}$，转移到 $(i+1, i, x, y)$，这相当于保留上一轮 $g$ 的 dp 值，否则就清空。

若 $a_{x}-a_{y}\ge a_{y}-a_{i+1}$，转移到 $(i, i-1, y, i + 1) = (i + 1, y, i - 1, i)$，也就是

$$f_{i+1,1}=\max_{2a_y - a_{x} \le a_{i + 1}}{y}$$

这个形式很适合用数据结构维护，对于的 $g_i$ 所有状态 $(i,i-1,x,y)$，我们维护以 $2a_y-a_x$ 为下标时，值为 $y$ 的序列 $s$，上面的转移可以写作：

$$f_{i+1,1}=\max_{-\infty \le p \le a_{i+1}}{s_p}$$

我们需要支持插入元素，求序列 $s$ 的前缀最大值。使用单调栈维护，查询的时候二分单调栈内最后一个下标 $\le a_{i+1}$ 的值。因为插入、查询的下标无序，需要用平衡树维护。这里采用 `std::map` 实现：

```cpp
struct ds {
	map<ll, ll> mp;
	void ins(ll j, ll k) { // i, i - 1, j, k
		ll val = a[k] * 2 - a[j];
		if(j == 0) val = 0;
		chkmax(mp[val], k);
		auto it = mp.find(val);
		if(it != mp.begin() && prev(it)->second > k) {
			mp.erase(it); return;
		}
		it = next(it);
		while(it != mp.end() && it->second <= k) it = mp.erase(it);
	}
	ll pre_max(ll p) {
		auto it = mp.upper_bound(p);
		return it == mp.begin() ? 0 : prev(it)->second;
	}
	void clear() { mp.clear(); }
	bool any() { return !mp.empty(); }
} g;
```

将 $O(n^2)$ 的代码简单替换一下可以得到最后的 $O(n \log n)$ 代码：

```cpp
g.ins(0, 1);

auto check = [](ll i, ll j, ll k) { return k == 0 || i == 0 || a[i] - a[j] >= a[j] - a[k]; };

for(int i = 1; i < n; i++) {
	f[i + 1][0] = g.pre_max(a[i + 1]);
	if(!check(i + 1, i, i - 1)) g.clear();
	
	if(i >= 2) {
		// i, x, i - 2, i - 1
		if(f[i][0] > 0) {
			ll x = f[i][0];
			if(check(i + 1, i, x)) g.ins(i - 2, i - 1);
			if(check(i - 2, i - 1, i + 1)) chkmax(f[i + 1][1], x);
		}
		// i, i - 2, x, i - 1
		if(f[i][1] > 0) {
			ll x = f[i][1];
			if(check(i + 1, i, i - 2)) g.ins(x, i - 1);
			if(check(x, i - 1, i + 1)) chkmax(f[i + 1][1], i - 2);
		}
	}
}
```
