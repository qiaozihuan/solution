赛时基本想出来怎么做了，但是细节很多也没有仔细做就放弃了。

首先考虑怎么 $O(n)$ 处理已知序列。

先引出两个结论:

- #### 向右移动序列的长度为负粒子数。
- #### 相邻两个粒子且其中一个粒子最后产生贡献的碰撞次数等于缝隙左侧的负粒子个数。

下面先证明这两个结论:

- 1.首先我们容易发现，最后肯定是从序列中间分开左边全部向左，右边全部向右，我们考虑模拟这个过程，当一个向右的序列遇到一个向左移动的例子，会使序列的最后一个元素弹出向左运动，而原本向左的粒子加入序列，此时序列长度不变，而若遇到向右的粒子则序列长度增加 1 ，由此可发现所有的正粒子不会影响向右的序列长度，因此向右序列长度为负粒子数，**该命题也等价于向左移动序列长度为正粒子数**。

- 2.由(1)的过程我们容易发现，每一个最后向左的粒子都会在序列中与前后粒子各碰撞自己在序列中的位置次后离开队列(与右边粒子碰撞次数比左边多1)，而其在序列中的位置其实就是左边的负粒子数(因为左边的正粒子不会影响序列长度不影响相对位置)，因此结论2也是对的。

#### 注意：这里只针对于最后向左运动的粒子，如果最后它向右运动则碰撞次数由右侧正粒子决定这里就不讨论了。

在我们知道这两个结论之后，我们就可以通过预处理出前缀的负粒子数和后缀的正粒子数来线性求解答案。

**此时搭配上爆搜可获得 Sub1 和 Sub3 的分数。**

接下来我们考虑如何改成正解，这里介绍我赛时想到的一种拆贡献的做法(好像有DP做法但是我不会)。

我们对于序列中的每个粒子单独考虑，考虑其最后会在哪些序列中对答案造成贡献。

首先由于我们刚才已经会怎么算出其碰撞次数了，因此我们只需要考虑一个粒子前面正，负粒子的个数即可知道它是否会产生贡献了。

对于 $i$ 粒子，它会产生贡献时需要满足的条件如下:

**- 至少有 $i$ 个正粒子 (这是为了保证其最后会向左运动)。**

**- 与不同粒子碰撞次数为奇数 (这是为了保证其最后为B型粒子)。**

同时我们容易发现的时，条件二只于其相邻两个粒子有关，而条件一也可以通过枚举其前方正粒子数从而算出后面至少放多少正粒子而满足。

所以我们要枚举 $S_{i-1}$， $S_i$， $S_{i+1}$ 分别是什么，然后计算哪些序列会对答案造成贡献，即可完成此题。

我们讲8种情况对应需要的奇偶性分别讨论，如下：

|+++|++-|+--|+-+|---|--+|-++|-+-|
|-|-|-|-|-|-|-|-|
|-1|1|2|3|0|1|1|0|

其中 $-1$ 表示永远不会贡献， $1$ 表示前面需要的正粒子个数为奇数，$2$ 表示前面需要的正粒子个数为偶数， $3$ 表示一定会产生贡献。

接下来就可以预处理组合数以及组合数的后缀和，因为最后右边的正粒子数只需要大于一个值而没有上限，因此可以处理后缀和，来做到 $O(n^2)$ 算答案。

由于用这个 $8$ 种情况的表来写代码非常复杂，所以本人代码~~抄袭~~**参考**了一点 5ab_juruo 的写法。

代码如下（温馨提示：别直接复制代码o.O）。

```cpp
#include"bits/stdc++.h"
#define int long long
#define ll long long
#define ull unsigned long long
#define pb push_back
#define pii pair<int,int>
#define fir first
#define sec second
#define bp __builtin_popcount
using namespace std;
ll read() {
	ll x = 0, fff = 1;
	char c;
	while ((c = getchar()) < '0' || c > '9')
		if (c == '-')
			fff = -1;
	while (c >= '0' && c <= '9')
		x = (x << 3) + (x << 1) + (c ^ 48), c = getchar();
	return x * fff;
}
const double eps = 1e-10;
const int N = 2e3 + 5;
const int M = 10;
const int V = 3e6;
const int mod = 998244383;
const int bse = 1e9 + 7;
const int inf = 1e18;
const double pi = acos(-1);
string s;

/* init */
int fac[N], ifac[N];
#define C(n,m) (fac[n] * ifac[m] % mod * ifac[m-n] % mod)
int s1[N], s2[N], s3[N];
int sc[N][N];
void init(int n) {
	fac[0] = 1;
	for(int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % mod;
	ifac[n] = pow(fac[n], mod - 2);
	for(int i = n - 1; i >= 0; i--) ifac[i] = ifac[i + 1] * (i + 1) % mod;
	for(int i = 0; i < n; i++) {
		s1[i + 1] = s1[i] + (s[i] == '?');
		s2[i + 1] = s2[i] + (s[i] == '+');
		s3[i + 1] = s3[i] + (s[i] == '-');
	}
	for(int i = 0; i <= n; i++) {
		for(int j = 0; j <= i; j++) sc[i][j] = C(i, j);
		for(int j = i; j; j--) (sc[i][j - 1] += sc[i][j]) %= mod;
	}
}
/* init */

int n;

bool ok(int x, char c) {
	if(c == '?') return 1;
	if(x == 1 && c != '+') return 0;
	if(x == 2 && c != '-') return 0;
	return 1;
}
signed main() {
	cin >> s;
	s = '+' + s;
	n = s.size();
	init(n);
	int ans = 0;
	for(int i = 1; i < n - 1; i++)
		for(int pr = 1; pr <= 2; pr++)
			if(ok(pr, s[i - 1]))
				for(int nw = 1; nw <= 2; nw++)
					if(ok(nw, s[i]))
						for(int nt = 1; nt <= 2; nt++)
							if(ok(nt, s[i + 1])) {
								if(pr == nt) {
									if(pr == 1 && nw == 2) (ans += sc[s1[n] - s1[i + 2] + s1[i - 1]][max(0ll, i + 1 - (s2[n] - s2[i + 2] + s2[i - 1] + 2))]) %= mod;
									continue;
								}
								int fir = (pr == 1 || nw == 2) ^ (s3[i - 1] & 1), dlt = (nw == 1) + 1;
								for(int j = fir; j <= s1[i - 1]; j += 2) (ans += C(s1[i - 1], j) * sc[s1[n] - s1[i + 2]][max(0ll, i + 1 - (s1[i - 1] - j + s2[i - 1] + dlt + s2[n] - s2[i + 2]))] % mod) %= mod;
							}
	printf("%lld\n", ans % mod);
	return 0;
}
```
