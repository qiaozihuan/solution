什么神秘区分题。

### 思路

考虑我们需要用一种尽量通俗的思路进行构造。

首先对于第一列，我们填上 $1-n$ 的所有数。

观察点对的要求相当于我们把所有的点对不重不漏的填在所有的位置。

那么我们可以把点对分为 $n-1$ 类。

定一点对的距离是两个数的差的绝对值，第 $i$ 类就是距离为 $i$ 的点对。

考虑第一类有 $n-1$ 个，第二类有 $n-2$ 个……

容易想到把第一类一次放在第二列，第二类放在第三列。

再考虑如何不重不漏的放入。

发现假如我们在第二列填入 $2-n$，即：

```
1 2
2 3
3 4
4 5
5 6
6
```

此时值域往右移了。

那么我们希望在第三列将值域往左移。

例如：

```
1 2
2 3 1
3 4 2
4 5 3
5 6 4
6
```

这样，就又移回来了。

这样不断放下去，很容易证明是对的。

### Code

考场代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

#define x first
#define y second
#define mp(x, y) make_pair(x, y)
#define fro(i, x, y) for(int i = (x);i <= (y);i++)
#define pre(i, x, y) for(int i = (x);i >= (y);i--)
#define dbg cerr << "Line " << __LINE__ << ": "
#define EVAL(x) #x " = " << (x)

typedef int64_t i64;
typedef uint32_t u32;
typedef uint64_t u64;
typedef __int128_t i128;
typedef __uint128_t u128;
typedef pair<int, int> PII;

bool ed;

const int N = 1000010;
const int mod = 998244353;

int n, m, id[N];
vector<int> to[N];

const int I = 1e6; char s[I];
template<typename T> inline void put(T a)
{
	int tp = 0; if(a < 0) cout.rdbuf()->sputc('-'), a = -a;
	if(!a) return cout.rdbuf()->sputc('0'), void();
	while(a) s[++tp] = a % 10 + 48 , a /= 10;
	while(tp) cout.rdbuf()->sputc(s[tp--]);
}
inline void put(const char *a) { while(*a) { cout.rdbuf()->sputc(*(a++)); } }
template<typename T, typename ...Args> inline void put(T x, Args ...args) { put(x), put(args...); }

inline bool cmp(int x, int y)
{
	return to[x].size() < to[y].size();
}

bool st;

signed main()
{
	// freopen("woof.in", "r", stdin);
	// freopen("woof.out", "w", stdout);
	ios::sync_with_stdio(0), cin.tie(0);
	double Mib = fabs((&ed-&st)/1048576.), Lim = 1024;
	assert(Mib<=Lim), cerr << " Memory: " << Mib << "\n";
	cin >> n >> m;
	int l = 2, r = n, op = 1;
	fro(i, 1, n) to[i].push_back(n - i + 1);
	while(l <= r)
	{
		fro(i, l, r)
			to[i].push_back(to[i].back() + op);
		if(op > 0) r--, op++;
		if(op < 0) l++, op--;
		op *= -1;
	}
	iota(id + 1, id + n + 1, 1);
	sort(id + 1, id + n + 1, cmp);
	fro(i, 1, n)
	{
		for(auto j : to[id[i]])
			put(j, " ");
		put("\n");
	}
	return 0;
}
```
