建议读者按照 c++ 中的位运算理解一些定义。

***

记 $\sim S$ 表示 $\{1,2\}\setminus S$。

图是这样的：


![image.png](https://cdn.luogu.com.cn/upload/image_hosting/xmkwhtfk.webp)

我们先假设第 $1$ 列的匹配情况为 $start$。

设 $mask_i$ 表示第 $i$ 列的是否有人情况。

设 $dp_{i,S}$ 表示当前到达第 $i$ 位，这一列已经匹配的集合为 $S$。


那么这一列还可以向右边连接的集合：$R=mask_i\cap mask_{i+1}\cap \sim S$。

那么我们枚举 $P\subseteq R$，那么匹配会增加 $|P|$。

以及，$P=\varnothing\land mask_i\cap \sim S=\{1,2\} $ 时，表示这一列之间（$\langle i,i+n\rangle$）可以连接，此时匹配加 $1$。直接转移 DP 即可。

但是第 $n$ 列怎么考虑？这里要对 $mask_{n+1}$ 特殊处理。容易发现这里的边扭了一下，因此 $mask_{n+1}$ 应该是考虑第 $i$ 列上下交换是否有人的情况（记为 $mask_{n+1}=\operatorname{rev}(mask_1)$）。

然后考虑最终的 DP 结果。要与 $start$ 的情况符合。但是注意这里还是要考虑扭转。所以最终结果是 $dp_{n+1,\operatorname{rev}(start)}$。


对每个 $start$ 跑 DP 即可。


代码也比较短：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fir(i, l, r) for(int i = l; i <= r; i++)
#define fpr(i, r, l) for(int i = r; i >= l; i--)
#define full(v) v.begin(), v.end()
#define endl '\n'
const int maxn = 1e6 + 10;
const int mod = 998244353;
array <int, 2> & operator *= (array <int, 2> & x, const array <int, 2> & y){
    if(x[0] != y[0]) x = max(x, y);
    else x[1] = (x[1] + y[1]) % mod;
    return x;
}
array <int, 2> operator + (array <int, 2> x, int z){return {x[0] + z, x[1]};}
array <int, 2> dp[2][4];
int n, mask[maxn];
#define bitswp(x) (((x & 1) << 1) | ((x & 2) >> 1))
const int inf = 1e9;
array <int, 2> DP(int start){//第一列被第 n 列占用的
	if(start & ~mask[1]) return {-inf, 0};
	fir(i, 0, 1) fir(s, 0, 3) dp[i][s] = {-inf, 0};
	dp[1][start] = {0, 1};
	fir(i, 1, n){
		fir(s, 0, 3) dp[i + 1 & 1][s] = {-inf, 0};
		fir(s, 0, 3){
			if(dp[i & 1][s][0] == -inf) continue ;
			int nxt = mask[i + 1], r = mask[i] & nxt & ~s;
			fir(p, 0, 3){
				if(p & ~r) continue ;
				dp[i + 1 & 1][p] *= dp[i & 1][s] + __builtin_popcount(p) + (! p && (mask[i] & ~s) == 3);
			}
		}
	}
	return dp[n + 1 & 1][bitswp(start)];
}
signed main(){
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	// freopen("neighbour.in", "r", stdin);
	// freopen("neighbour.out", "w", stdout);
	string s;
	cin >> n >> s, s = " " + s;
	if(n == 1){
		if(s == " oo") cout << "1 1";
		else cout << "0 1";
		return 0;
	}
	fir(i, 1, n) mask[i] = (s[i] & 1) | (s[i + n] & 1 << 1);
	mask[n + 1] = bitswp(mask[1]);
	array <int, 2> ans = {-inf, 0};
	ans *= DP(0), ans *= DP(1), ans *= DP(2), ans *= DP(3);
	cout << ans[0] << ' ' << ans[1];
	return 0;
}

```
