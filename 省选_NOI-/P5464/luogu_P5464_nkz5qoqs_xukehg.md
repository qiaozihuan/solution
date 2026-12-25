模拟赛场切紫，爽！

注意到我们只关心集合的形态，因此我们可以将线段排序，使得答案中的线段按左端点升序。观察可以发现，把原有的一个答案加入一条线段时，记最右的两个的点位置为 $j$ 和 $k$，则加入的线段的左端点处于 $(j,k]$ 中，只有一个线段需要特殊处理。这里记线段的左端点为 $l_i$，右端点为 $r_i$。

考虑动态规划。设 $dp_{i,j,k}$ 表示前 $i$ 个点的次最右点在 $j$，最右的点在 $k$ 的方案数（描述得有点抽象）。有以下几种递推：

1. $dp_{i,j,k} = dp_{i - 1,j,k}$，即把前面的答案统计进来。

2. $dp_{i,k + 1,r_i} + \sum_{j = 1}^{l_i}dp_{i - 1,j,k}$，即转移的区间与该线段有交但并不包含，此时 $1 \leq k \leq l_i$。

3.  $dp_{i,r_i + 1,k} + \sum_{j = 1}^{l_i}dp_{i - 1,j,k}$，即转移的区间包含该线段，此时 $k > r_i$。

这样做空间时间都太大，考虑优化。

我们观察到 $2$ 式和 $3$ 式都在求 $\sum_{j = 1}^{l_i}dp_{i - 1,j,k}$，即右端点在 $k$ 的前 $l_i$ 个数之和。弱智的我写了树状数组，其实直接前缀和就行了。

我们发现参与转移的区间除了 $1$ 式外两两不交，于是我们把 $1$ 式丢到后面，然后就可以去掉 $i$ 了。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2005,mod = 1e9 + 7;

int n;
int l[N],r[N];
struct SEG{int lef,righ;}seg[N];
bool cmp(SEG x,SEG y){return (x.lef == y.lef ? x.righ < y.righ : x.lef < y.lef);}
int dp[2 * N + 5][2 * N + 5];
struct BIT{
	int tr[2 * N + 5];
	#define lbt(x) (x & -x)
	void insert(int x,int p){for (int i = x;i <= 2 * N;i += lbt(i)) (tr[i] += p) %= mod;}
	int query(int x){int res = 0;for (int i = x;i;i -= lbt(i)) res = (res + tr[i]) % mod;return res;}
}bit1[2 * N + 5];
signed main(){
//  	freopen("count.in","r",stdin);
//  	freopen("count.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;for (int i = 1;i <= n;i++) cin >> seg[i].lef >> seg[i].righ;
	sort(seg + 1,seg + 1 + n,cmp);for (int i = 1;i <= n;i++) l[i] = seg[i].lef,r[i] = seg[i].righ;
	for (int i = 1;i <= n;i++){
		for (int k = r[i] + 1;k < 2 * N;k++){
			dp[r[i] + 1][k] = (dp[r[i] + 1][k] + bit1[k].query(l[i])) % mod;
			bit1[k].insert(r[i] + 1,bit1[k].query(l[i]));
		}
		for (int k = l[i];k <= r[i];k++){
			dp[k + 1][r[i]] = (dp[k + 1][r[i]] + bit1[k].query(l[i])) % mod;
			bit1[r[i]].insert(k + 1,bit1[k].query(l[i]));
		}		
		dp[l[i]][r[i]] = (dp[l[i]][r[i]] + 1) % mod;bit1[r[i]].insert(l[i],1);
	}
	int ans = 0;
	for (int i = 1;i < 2 * N;i++){
		for (int j = i - 1;j < 2 * N;j++) ans = (ans + dp[i][j]) % mod;
	}cout << ans << "\n";
}
/*
5
12 97
66 89
79 96
96 147
97 155
*/ 
```
