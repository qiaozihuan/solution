这辈子做的第三个 dp of dp。

题意是给你 $S$ 这个串，长为 $n$，问你有对于每一个 $k \in [0,n]$ 多少和 $S$ 的 LCS 为 $k$，长度为 $m$ 的串 $T$。

考虑小朋友写的 LCS 怎么写。不妨设 $f_{i,j}$ 表示 $T$ 取到前 $i$ 位，$S$ 取到第 $j$ 位的最长公共子序列长度。

考虑设 $g_{i,s}$ 表示 $T$ 取到前 $i$ 位，$s=\{f_{i,j}\}$（一个集合，包含且仅包含对于当前 $i$ 所有的 $f_{i,j}$ 的值，将其全部打入 $g$ 的状态，这种做法称之为 dp of dp）的方案数。

但是显然向数组的一维中打入一个集合比较困难，考虑如何优化。

不难发现 $f$ 的增长十分缓慢，当 $j \rightarrow j+1$ 时，$f$ 可能 $+1$ 或者 $+0$。于是考虑只将这里的 $+1,+0$ 压入状态（即差分）。

显然直接二进制状态压缩即可。而该序列代表的最终的 LCS 长度即为 `__builtin_popcount(s)`。

注意这里的每一个二进制状态都表示一行 $f$ 数组，而非其他乱七八糟的东西。

上代码好解释一点。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 1e9 + 7;
int n , m , g[1010][1 << 16] , f[20] , nf[20] , ans[20] , pow2[20] , mp[1 << 16][5];
string S , T;
inline void add(int &x , int y) {x = (x + y > mod ? x + y - mod : x + y);}
inline int getnum(char c)
{
	if(c == 'A') return 1;
	if(c == 'C') return 2;
	if(c == 'G') return 3;
	if(c == 'T') return 4;
	assert(false) , __builtin_unreachable();
}
int F(int s , char c)
{
	for(int i = 1 ; i <= n ; i ++) f[i] = f[i - 1] + ((s >> (i - 1)) & 1);
	int ans = 0;
	for(int i = 1 ; i <= n ; i ++) nf[i] = max({f[i - 1] + (c == S[i]) , nf[i - 1] , f[i]}) , ans += (nf[i] - nf[i - 1]) * pow2[i - 1];
	return ans;
}
void solve()
{
	cin >> S; S = '_' + S; scanf("%d" , &m); n = S.size() - 1;
	g[0][0] = 1;
	for(int s = 0 ; s < (1 << n) ; s ++) for(char c : {'A' , 'C' , 'G' , 'T'}) mp[s][getnum(c)] = F(s , c);
    // for(int i = 0 ; i < m ; i ++) for(int s = 0 ; s < (1 << n) ; s ++) if(g[i][s]) for(char c : {'A' , 'C' , 'G' , 'T'}) add(g[i + 1][F(s , c)] , g[i][s]);
	for(int i = 0 ; i < m ; i ++) for(int s = 0 ; s < (1 << n) ; s ++) if(g[i][s]) for(char c : {'A' , 'C' , 'G' , 'T'}) add(g[i + 1][mp[s][getnum(c)]] , g[i][s]);
	for(int s = 0 ; s < (1 << n) ; s ++) add(ans[__builtin_popcount(s)] , g[m][s]);
	for(int i = 0 ; i <= n ; i ++) printf("%d\n" , ans[i]);
	memset(g , 0 , sizeof(g)) , memset(f , 0 , sizeof(f)) , memset(nf , 0 , sizeof(nf)) , memset(ans , 0 , sizeof(ans)) , memset(mp , 0 , sizeof(mp));
}
// g[i][s] --> T 填到第 i 位，状态数为 s 的方案数
// f[i] S:i T:_ -1
// nf[i] S:i T:_
signed main()
{
	pow2[0] = 1;
	for(int i = 1 ; i <= 15 ; i ++) pow2[i] = pow2[i - 1] * 2;
	int t; scanf("%d" , &t);
	while(t --) solve();
	return 0;
}
```

函数 $F(s,c)$ 中的 $s$ 表示上一行（$T$ 填到 $i-1$ 位时）整个 $f_{i-1,j}$ 的状态。其中的 $c$ 表示 $T_i$ 填入的字符。

在这个函数中，首先通过 $s$ 计算了上一行的 $f$ 值（这里使用一维数组）。接着计算当前行的 $nf$ 值。然后将其再次压入二进制并返回。

可以先看注释掉的那行，转移就是将 $g_{i+1,F(s,c)}$ 加上 $g_{i,s}$，原因是显著的。

直接这么写是会 T 掉的。

然后需要在这上面加一些巨大的优化。

- 提前预处理出所有的 $F(s,c)$，因为这只和状态与 $4$ 个字符 `A,C,G,T` 有关。这样在转移的时候就避免了重复计算过多次 $F(s,c)$ 的值。
- 判断 $g_{i,s}$ 是否有值。这个原因显然。其实容易发现有很多 $g_{i,s}$ 都是 $0$ 方案的，找一个小点的样例输出输出就能看出来了。

如此的时间复杂度为 $O(T\times2^nm \times4)$。当然有一些 $<1$ 的常数。

于是可以通过此题。
