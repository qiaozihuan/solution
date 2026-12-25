首先我们可以令 $a \gets a \bmod b$，因为很明显 $\lfloor \frac{x+a}{b} \rfloor=\lfloor \frac{y+a}{b} \rfloor$ 当且仅当 $\lfloor \frac{x+a \bmod b}{b} \rfloor=\lfloor \frac{y+a \bmod b}{b} \rfloor$，然后数据范围就变成 $0 \leq a \lt b \leq 500$ 了。

观察这个题，发现好像线段树、树状数组啥的都倒闭了，那就使用分块！

我们把序列中每 $\mathcal{O}(\sqrt n)$ 个数分成一块，查询可以整块 $\mathcal{O}(1)$ 查表，散块、块与块结合处暴力，总复杂度 $\mathcal{O}(\sqrt n)$。

然而预处理有点烦。

预处理时，我们先枚举 $b$，然后对于每个 $b$ 希望能算出该块内每个 $a$ 有多少个满足条件的位置。

这个怎么算？注意到对于每个 $b$，在模 $b$ 意义下，对于每个 $i$，满足 $\lfloor \frac{A_i+a}{b} \rfloor=\lfloor \frac{A_{i+1}+a}{b} \rfloor$ 的是一个区间，但是如果 $|A_i-A_{i+1}| \geq b$ 那肯定不行，这一块一个直观的理解就是你把 $0 \sim b-1$ 分成一组，$b \sim 2b-1$ 分成一组，以此类推，就会发现 $\lfloor \frac{x}{b} \rfloor=\lfloor \frac{y}{b} \rfloor$ 当且仅当 $x$ 和 $y$ 在同一组里，不妨设 $x \leq y$，把 $[x,y]$ 看成一个线段，可以比较直观地理解。

然后我们就可以对于每个 $(b,i)$ 把 $a$ 的范围解出来（具体见代码，这里不赘述），就做完啦！

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned;

using i128 = __int128;
using u128 = unsigned __int128;

mt19937_64 mrand((u64)random_device{}() << 32 ^ random_device{}() ^
	chrono::high_resolution_clock::now().time_since_epoch().count());
template<class T = i64,class T2>T rnd(T l,T2 r){
return uniform_int_distribution<T>(l,r)(mrand);}

struct kuai{
	vector<int> a;
	vector<vector<int>> qs;
	int l = 0,r = 0;
	kuai() : qs(501,vector<int>(506)){}
	void add(int x){a.push_back(x);}
	int size(){return a.size();}
	void start(int &x){
		l = x,r = x + a.size() - 1;
		x += a.size();

		for (int i = 0;i < r - l;i++){
			int x = a[i],y = a[i + 1];
			if (x > y) swap(x,y);
			for (int b = 1;b <= 500;b++){
				int vl = x / b * b;
				if (y - x >= b) continue;
				{
					int la = max(vl - x,vl - y),ra = min(vl + b - x - 1,vl + b - y - 1);
					if (la <= ra){
						if (la >= 0) qs[b][la]++,qs[b][ra + 1]--;
						else if (ra < 0) qs[b][la + b]++,qs[b][ra + b + 1]--;
						else qs[b][la + b]++,qs[b][0]++,qs[b][ra + 1]--;
					}
				}
			}
		}

		for (int b = 1;b <= 500;b++)
			for (int j = 1;j < b;j++)
				qs[b][j] += qs[b][j - 1];
	}
};

int main (){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);

	int n,m;
	cin >> n >> m;

	vector<int> a(n + 1);

	vector<kuai> k;

	for (int i = 1;i <= n;i++){
		cin >> a[i];
		if (k.empty()||k.back().size() > (int)sqrt(n) * 2.5 + 1)
			k.emplace_back();
		k.back().add(a[i]);
	}

	int top = 1;

	for (auto &i:k)
		i.start(top);

	int prv = 0;

	for (;m--;){
		int l,r,A,b;
		cin >> l >> r >> A >> b;
		l ^= prv,r ^= prv,A ^= prv,b ^= prv;
		A %= b;
		int ans = 0,msl = 1e9,mar = 0;

		for (auto &i:k){
			if (l <= i.l&&i.r <= r) msl = min(msl,i.l),mar = max(mar,i.r),ans += i.qs[b][A];
			if (i.l > l&&i.l <= r) ans += ((a[i.l - 1] + A) / b == (a[i.l] + A) / b);
		}

		if (msl > mar){
			ans = 0;
			for (int i = l;i < r;i++)
				ans += ((a[i] + A) / b == (a[i + 1] + A) / b);
		}else{
			for (int i = l;i + 1 < msl;i++)
				ans += ((a[i] + A) / b == (a[i + 1] + A) / b);
			for (int i = mar + 1;i < r;i++)
				ans += ((a[i] + A) / b == (a[i + 1] + A) / b);
		}

		cout << (prv = ans) << '\n';
	}
}
```
