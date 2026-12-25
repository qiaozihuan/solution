知道结论后就没有难度，虽然不知道也没有多难就是了。

考虑最大 $k$ 一定可以用若干个质因数次幂拼出来。因为显然对于一个长度 $t > 2$ 的环 $v_1, \cdots, v_t$（从小到大排序），第一个位置最小可以填写 $v_2$，然后第二个位置如果 $t \neq 2$ 不能填 $v_1$ 所以最小可以填 $v_3$，以此类推，可知最优方案是 $v_2, \cdots, v_t, v_1$。由此我们发现，对于一个排列，我们把环按照从小到大的顺序放置是最优的（对于两边环长序列第一个不同的位置，小环比大环更优），同时，对于两个环长序列方案，字典序更小的更优。而由于按照质数次幂拼 $k$ 的方案 $1$ 的数量一定是唯一且最多的（最小的两个质数的一次幂乘积 $2 \times 3 = 6 > 2 + 3$，故分开放一定更优），所以这个方案一定最优。

对于这个方案，直接对着最大 $k$ 地皮即可，设 $dp_{i, j}$ 表示考虑到了 $i$ 个质数，和 $j$ 的最大 $k$，转移就是枚举当前质数选择了多少次，直接转移即可，注意这里直接乘爆 ll 了，取一个老哥继续做，乘法变成加法。

这个可以提前 DP，记一下转移，到时候直接构造即可。

你空间是炸的因为 $n^2$ 空间，这个题滚动数组是没有用处的，因为你需要构造方案。你发现比较大的质数都是无用的，具体的，写个这个做法打个表发现也就用到大概前 $70$ 个质数，你就只对这几个质数做就做完了。

```cpp
int n;
bool isnp[10010];
int pcnt, pr[10010];
double dp[80][10010];
int trans[80][10010];
void Sieve() {}
void DP() {
	dp[0][0] = 0;
	for(int i = 1; i <= 10000; i++) dp[0][i] = -1e15;
	for(int i = 1; i <= 75; i++) {
		double lg = log2(pr[i]);
		for(int j = 0; j <= 10000; j++) {
			dp[i][j] = dp[i - 1][j], trans[i][j] = 0;
			int t = pr[i], cnt = 1;
			while(t <= j) {
				if(dp[i][j] < dp[i - 1][j - t] + lg * cnt) dp[i][j] = dp[i - 1][j - t] + lg * cnt, trans[i][j] = t;
				t *= pr[i], cnt++;
			}
		}
	}
}
void Construct() {
	int mxp = 0;
	for(int i = 1; i <= n; i++) if(dp[75][i] > dp[75][mxp]) mxp = i;
	vector<int> cs; cs.clear();
	for(int i = mxp + 1; i <= n; i++) cs.push_back(1);
	for(int i = 75; i >= 1; i--) {
		if(trans[i][mxp] != 0) {
			cs.push_back(trans[i][mxp]);
			mxp -= trans[i][mxp];
		}
	}
	sort(cs.begin(), cs.end());
	int cur = 1;
	for(int i = 0; i < cs.size(); i++) {
		for(int j = cur + 1; j <= cur + cs[i] - 1; j++) cout << j << ' ';
		cout << cur << ' ';
		cur += cs[i];
	}
	cout << '\n';
}
signed main() {
	int T;
	cin >> T; Sieve(); DP();
	while(T--) {
		cin >> n;
		Construct();
	}
	return 0;
}
```
