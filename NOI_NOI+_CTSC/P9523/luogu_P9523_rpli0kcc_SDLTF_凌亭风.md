今天考试考了这题，于是来补一下。

先说直接按题意模拟，写四个循环来检查每个字串出现次数，这个做法是复杂度太高，不能接受。

那么想一想一下最终的结果是怎样构成的。先把问题弄简单一点。设 $a_1,a_2,a_3,\cdots$ 为手打字符，$T$ 表示剪切字符。假设你只用了一次复制粘贴操作，并且复制粘贴操作是优于手打的，最终的字符串构成应该是形如：
$$
S = a_1+T+a_2+T+a_3+T+\cdots
$$
的一个**由剪切字符和手打字符**交错出现构成的字符串。

多次使用剪切板，反正我不会用 AC 自动机或者 SAM 维护，那么考虑使用区间动规。

我的基本思路是：假设你要凑出的这个字符串是 $S$，其中有一个出现次数多的字串是 $T$，那我就要先想着把这个 $T$ 凑出来，然后把它弄到剪切板里去，接着用手打和剪切交错的方式凑出答案。

于是整个问题，就变成了你怎么把 $T$ 给搞出来。

设 $f_{i,j}$ 表示区间 $[i,j]$ 的答案，考虑转移。

使用操作一，转移显然：$f_{i,j} = A + \min \{ f_{i+1,j},f_{i,j - 1} \}$。

接下来枚举 $[i,j]$ 的所有 border 去计算当 $T=S[i,k]$ 时的答案。这一步容易想到 KMP ，对于每个后缀预处理 $next$ 就可以完成。

那最后的问题来源于，如何快速求出 $[l,r]$ 最多能选出多少个不重复的 $[i,k]$。这一步用倍增处理一下和 $S[i,j]$ 相同的不重复的后 $2^k$ 个字串即可得到。

由于相同的字串只计算一次，字符串哈希配合哈希表即可实现记忆化。总共的复杂度是 $O(n^2\log n)$ 的。

一些关键代码：

```cpp
// ...
for(int k = 0, i = 1; i <= n; ++ i) {
	for(int j = 1; j <= n - i + 1; ++ j) b[++ k] = {cal(j, j + i - 1), j};
	sort(b + 1, b + T + 1, [](pi &x, pi &y) { return x.fi != y.fi ? x.fi < y.fi : x.se > y.se; } );
	int p = 1;
	for(int j = 1; j <= k; ++ j) {
		while(p < j && b[p].fi     != b[j].fi) 		++ p;
		while(p < j && b[j].se + i <= b[p + 1].se)  ++ p;
		if   (p < j && b[j].se + i <= b[k].se)		ste[0][b[j].se][i] = b[p].se;
	}
}

// ...
const int P = 19260817;
for(int r = 1; r <= n; ++ r) for(int l = r; l >= 1; -- l) {
	if(l == r) f[l][r] = costA; 
	else {
		ull tt = cal(l, r), now = tt % P;
		while(kkey[now] && kkey[now] != tt) ++ now;
		if(kkey[now]) f[l][r] = g[now];
		else {
			kkey[now] = tt;
			ull cur = min(f[l + 1][r], f[l][r - 1]) + costA;
			int md = (r - l + 1) >> 1, k = nxt[l][r];
			while(k && k > md) k = nxt[l][l + k - 1];
			for(int cnt, sum, p; k; k = nxt[l][l + k - 1]){
				cnt = r - l + 1, sum = 2, p = l;
				for(int i = 11; i >= 0; -- i) if(ste[i][p][k] && ste[i][p][k] + k - 1 <= r - k)p = ste[i][p][k], sum += 1 << i;
				cnt -= sum * k;
				cur = min(cur, f[l][l + k - 1] + costB + sum * costC + cnt * costA);
			}
			f[l][r] = g[now] = cur;
		}
	}
}
