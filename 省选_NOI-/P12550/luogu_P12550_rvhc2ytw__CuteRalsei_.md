## $|\Sigma| \le 2$

怎么做。

考虑其实本质上就是 $\texttt{AB}\Longrightarrow \texttt {BA}$。

然后我们设 $\texttt A>\texttt B$，那么有结论：

> **结论 1**：答案为逆序对数量。

具体证明可以感性理解，大概就是每次操作最靠后的相邻 $\texttt {AB}$ 对。由于**只有两种字符**，逆序对数量这个一定可以达到；另一方面，显然答案不超过逆序对数量。

## 原题
设 $pa,pb,pc$ 分别为前缀 $\texttt{A},\texttt B,\texttt C $ 出现次数。

设 $pab_i$ 表示 $[1,i]$ 中 $\texttt A,\texttt B$ 组成的逆序对的数量。

对于区间 $[l,r]$ 的 $\texttt A,\texttt B$ 逆序对：
- 首先有 $pab_r-pab_{l-1}$。
- 还存在：$\texttt A\cdots(l)\cdots \texttt B$ 的情况。也就是 $pa_{l-1}(pb_{r}-pb_{l-1})$。


设 $s[l,r]$ 的字符集为 $\Sigma_{[l,r]}$。


所以我们现在知道了：

$$
\operatorname{inv}_{\texttt {AB}}(l,r)=pab_r-pab_{l-1}-pa_{l-1}(pb_r-pb_{l-1})
$$

设 $f_i$ 表示 $[1,i]$ 的最大交换次数。

$$
f_i=\max_{|\Sigma_{[j+1,i]}|\le 2}f_j+\operatorname{inv}_{*,*}(j+1,i)
$$

设 $l_i$ 表示 $\displaystyle\max_{|\Sigma_{[j,i]}|\le 2}j$。也就是 $i$ 向右扩展满足字符集最远。

$e_i$ 表示 $i$ 所在同色连续段的右端点。

这又啥用呢？

> **结论 2**：假设你有一个字符集为 $2$ 的串 $s[x,y]$，显然不会切成 $s[x,p],s[p+1,x]$。

这是显然的。
> **结论 3**：一个字符相同的连续段，永远不会被切开。

假设一个连续段：$[L]\texttt{AAA}[R]$，其中 $[L],[R]$ 是左边、右边的段。

那么要么划分成 $[L]\texttt{AAA},[R]$，要么 $[L],\texttt{AAA}[R]$。

所以转移的时候，考虑连续段 $[l_i,e_{l_i}]$：

- 归左边：$f_i\gets f_{e_{l_i}}$。
- 归右边：$f_i\gets f_{l_i-1}$。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define fir(i, l, r) for(int i = l; i <= (int) r; i++)
#define fpr(i, r, l) for(int i = r; i >= (int) l; i--)
#define full(v) v.begin(), v.end()
#define endl '\n'

struct timer{
	double t;
	timer(){t = (double) clock() / CLOCKS_PER_SEC;}
	~timer(){cerr << (double) clock() / CLOCKS_PER_SEC - t;}
};

using ll = long long;
const int maxn = 1e6 + 10;
int pa[maxn], pb[maxn], pc[maxn], l[maxn], e[maxn];
ll pab[maxn], pbc[maxn], pca[maxn], f[maxn];
#define inv(u, v, l, r) (p##u##v[r] - p##u##v[l - 1] - 1ll * p##u[l - 1] * (p##v[r] - p##v[l - 1]))
#define A(l, r) (bool) (pa[r] - pa[l - 1])
#define B(l, r) (bool) (pb[r] - pb[l - 1])
#define C(l, r) (bool) (pc[r] - pc[l - 1])
#define S(l, r) (A(l, r) + B(l, r) + C(l, r))
#define get(l, r) ((A(l, r) && B(l, r)) ? inv(a, b, l, r) : (B(l, r) && C(l, r)) ? inv(b, c, l, r) : inv(c, a, l, r))
void cha(ll &a, ll b){a = max(a, b);}
signed main(){
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	int T;
	cin >> T;
	while(T--){
		int n;
		cin >> n;
		string s;
		memset(f, 0, sizeof(ll) * (n + 1));
		cin >> s; s = " " + s;
		fir(i, 1, n){
			pa[i] = pa[i - 1] + (s[i] == 'A');
			pb[i] = pb[i - 1] + (s[i] == 'B');
			pc[i] = pc[i - 1] + (s[i] == 'C');
			pab[i] = pab[i - 1] + (s[i] == 'B') * pa[i - 1];
			pbc[i] = pbc[i - 1] + (s[i] == 'C') * pb[i - 1];
			pca[i] = pca[i - 1] + (s[i] == 'A') * pc[i - 1];
		}
		e[n] = n;
		fpr(i, n - 1, 1) e[i] = s[i] ^ s[i + 1] ? i : e[i + 1];
		iota(l + 1, l + n + 1, 1);
		while(l[n] && S(l[n], n) <= 2) l[n]--;
		l[n]++;
		fpr(i, n - 1, 1){
			l[i] = l[i + 1];
			while(l[i] && S(l[i], i) <= 2) l[i]--;
			l[i]++;
		}
		f[0] = 0;
		fir(i, 1, n){
			const int r = e[l[i]];
			if(r < i) cha(f[i], f[r] + get(r + 1, i));
			cha(f[i], f[l[i] - 1] + get(l[i], i));
		}
		cout << f[n] << endl;
	}

	return 0;
}

```
:::
