给一个比较好理解的做法，跑的飞快。


首先发现不同数字之间是独立的。举个例子，假设第一次出现不够的那个数字是 $5$，那么无论你把每个箱子里其他数字的个数增加多少，都不会改变答案。这就是不同数字之间独立。


这启发我们想到，由于同时处理所有数字很麻烦，不妨把限制弱化，枚举每种数字，同时令每个箱子里面的其他数字都是无限多，最后将每种数字得到的答案取 $\min$，其实得到的这些答案就是什么时候某个数字被用到了极限。显然地，最终的答案肯定在这 $10$ 个数里面。


我们来考虑对于一个数字 $d$，如何得到它会在哪个数被用尽。设 $sum_{d, k}$ 表示数字 $d$ 在 $1$ 到 $k$ 这 $k$ 个数里出现的次数总和，我们肯定是要找到一个最小的 $k$ 满足 $sum_{d, k} > k \cdot i_d$，这个 $k$ 就是 $d$ 第一次不够的时候。发现维护这个似乎有点困难，我们直接令 $cnt_{d, k}$ 表示 $d$ 在数 $k$ 中出现的次数，条件也就转化为求最小的 $k$ 满足 $\sum_{i = 1}^k \left( cnt_{d, i} - i_d \right) > 0$，由此我们可以设每个数的权值 $p_k = cnt_{d, k} - i_d$。于是我们可以枚举这个 $k$ 的位数，假设当前枚举到的位数是 $w$，并给这一位填上了 $t$，通过记忆化搜索快速得到 $[t \cdot 10^{k - 1},(t + 1) \cdot 10^{k - 1} - 1]$ 的 $p$ 之和，由于注意到每个数的权值里都有 $-i_d$，我们不妨直接将这个负权加到记忆化搜索的起始权值里避免麻烦，也就是下文代码里的：
```cpp
num = (i == dig) - cnt[dig];
```

我们想要知道其中有没有哪个位置满足上面的条件，我们还要维护一个前缀和的最大值，来判断 $k$ 是否存在在这个区间里。


但是，取到区间前缀最大值的地方，显然不一定是我们要的最小的 $k$，但我们可以在这个区间分治下去，去分治每个位置填什么，相当于隐式地建出了一棵十叉树，并在书上找到第一个满足 $\sum_{i = 1}^k \left( cnt_{d, i} - i_d \right) > 0$ 的位置。


看到样例就知道要写高精度，而且拼数的时候，由于我写的是倒着拼的，所以需要预处理 $10$ 的幂次，当然只需要需要什么就处理到哪就好了，动态地更新 `pow10`。


代码比较长，但是一半以上都是高精度。


::::success[Code]
```cpp
#include <bits/stdc++.h>
// #include <bits/extc++.h>
// using namespace __gnu_pbds;
using namespace std;
#define int long long
#define ull unsigned long long
#define endl '\n'
struct Big {
	static const int base = 1e9;
	vector<int> a;
	int sg;
	Big(int x = 0) { *this = x; }
	Big& operator = (int x) {
		a.clear();
		if(x == 0) {
			sg = 0;
			return *this;
		}
		sg = x < 0 ? -1 : 1;
		ull y = x < 0 ? -(ull)x : x;
		while(y) {
			a.push_back(y % base);
			y /= base;
		}
		return *this;
	}

	void trim() {
		while(!a.empty() && a.back() == 0) a.pop_back();
		if(a.empty()) sg = 0;
	}

	static int cmp(const Big &x, const Big &y) {
		if(x.a.size() != y.a.size()) return x.a.size() < y.a.size() ? -1 : 1;
		for(int i = (int)x.a.size() - 1; i >= 0; i --) {
			if(x.a[i] != y.a[i]) return x.a[i] < y.a[i] ? -1 : 1;
		}
		return 0;
	}

	static Big add(const Big &x, const Big &y) {
		Big z;
		z.sg = 1;
		int n = max(x.a.size(), y.a.size());
		z.a.assign(n, 0);
		int c = 0;
		for(int i = 0; i < n; i ++) {
			int t = c;
			if(i < (int)x.a.size()) t += x.a[i];
			if(i < (int)y.a.size()) t += y.a[i];
			z.a[i] = t % base;
			c = t / base;
		}
		if(c) z.a.push_back(c);
		z.trim();
		return z;
	}

	static Big sub(const Big &x, const Big &y) {
		Big z;
		z.sg = 1;
		z.a.assign(x.a.size(), 0);
		int c = 0;
		for(int i = 0; i < (int)x.a.size(); i ++) {
			int t = x.a[i] - c;
			if(i < (int)y.a.size()) t -= y.a[i];
			if(t < 0) t += base, c = 1;
			else c = 0;
			z.a[i] = t;
		}
		z.trim();
		return z;
	}

	Big operator - () const {
		Big z = *this;
		z.sg = -z.sg;
		return z;
	}

	friend Big operator + (const Big &x, const Big &y) {
		if(x.sg == 0) return y;
		if(y.sg == 0) return x;
		if(x.sg == y.sg) {
			Big z = add(x, y);
			z.sg = x.sg;
			return z;
		}
		int k = cmp(x, y);
		if(k == 0) return Big(0);
		if(k > 0) {
			Big z = sub(x, y);
			z.sg = x.sg;
			return z;
		}
		Big z = sub(y, x);
		z.sg = y.sg;
		return z;
	}

	friend Big operator - (const Big &x, const Big &y) {
		return x + (-y);
	}

	friend Big operator * (const Big &x, int m) {
		if(x.sg == 0 || m == 0) return Big(0);
		Big z;
		z.sg = x.sg * (m < 0 ? -1 : 1);
		ull mm = m < 0 ? -(ull)m : m;
		ull c = 0;
		z.a.resize(x.a.size());
		for(int i = 0; i < (int)x.a.size(); i ++) {
			ull t = (ull)x.a[i] * mm + c;
			z.a[i] = t % base;
			c = t / base;
		}
		while(c) {
			z.a.push_back(c % base);
			c /= base;
		}
		z.trim();
		return z;
	}

	friend Big operator * (int m, const Big &x) {
		return x * m;
	}

	friend bool operator < (const Big &x, const Big &y) {
		if(x.sg != y.sg) return x.sg < y.sg;
		if(x.sg == 0) return false;
		int k = cmp(x, y);
		return x.sg == 1 ? k < 0 : k > 0;
	}

	friend bool operator == (const Big &x, const Big &y) {
		return x.sg == y.sg && x.a == y.a;
	}

	friend bool operator != (const Big &x, const Big &y) {
		return !(x == y);
	}

	friend bool operator > (const Big &x, const Big &y) {
		return y < x;
	}

	friend bool operator <= (const Big &x, const Big &y) {
		return !(y < x);
	}

	friend bool operator >= (const Big &x, const Big &y) {
		return !(x < y);
	}

	friend ostream& operator << (ostream &out, const Big &x) {
		if(x.sg == 0) return out << 0;
		if(x.sg < 0) out << '-';
		out << x.a.back();
		for(int i = (int)x.a.size() - 2; i >= 0; i --)
			out << setw(9) << setfill('0') << x.a[i];
		return out;
	}
};
typedef pair <int, int> pii;
typedef pair <Big, Big> pBB;
vector <Big> pow10;
// Big qpow(Big x, int a) {
// 	Big res = 1;
// 	while (a) {
// 		if(a & 1) res = res * x;
// 		x = x * x;
// 		a >>= 1;
// 	}
// 	return res;
// }
map <pii, pBB> mp;
pBB calc(int wei, int num, int dig) {
	if(mp.find({wei, num}) != mp.end()) return mp[{wei, num}];
	if(!wei) {
		return mp[{wei, num}] = {Big(num), max(Big(0), Big(num))};
	}
	pBB res = {Big(0), Big(0)};
	for (int i = 0; i < 10; i ++) {
		auto to = calc(wei - 1, num + (dig == i), dig);
		res.second = max(res.second, res.first + to.second);
		res.first = res.first + to.first;
	}
	mp[{wei, num}] = res;
	return res;
}
Big getnum(int wei, int num, int dig, Big bef) {
	if(!wei) {
		return Big(0);
	}
	for (int i = 0; i < 10; i ++) {
		auto to = calc(wei - 1, num + (i == dig), dig);
		if(to.second + bef > Big(0)) {
			Big res = getnum(wei - 1, num + (i == dig), dig, bef);
			while (pow10.size() < wei) pow10.push_back(pow10.back() * 10ll);
			res = res + pow10[wei - 1] * i;
			return res;
		}
		bef = bef + to.first;
	}
	return Big(-114514);
}
int cnt[10];
Big solve(int dig) {
	mp.clear();
	int wei = 1;
	Big bef = 0;
	while (1) {
		for (int i = 1; i < 10; i ++) {
			int num = (i == dig) - cnt[dig];
			auto to = calc(wei - 1, num, dig);
			if(to.second + bef > Big(0)) {
				Big ans = getnum(wei - 1, num, dig, bef);
				while (pow10.size() < wei) pow10.push_back(pow10.back() * 10ll);
				ans = ans + pow10[wei - 1] * i;
				return ans;
			}
			bef = bef + to.first;
		}
		wei ++;
	}
}
signed main(void) {
    ios :: sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    pow10.push_back(Big(1));
    for (int i = 0; i < 10; i ++) cin >> cnt[i];
    Big ans = -114514;
	for (int i = 0; i < 10; i ++) {
		Big now = solve(i);
		if(ans == Big(-114514) || ans > now) {
			ans = now;
		}
	}
	ans = ans - Big(1);
	cout << ans;
    return 0;
}
```
::::
