## 题解背景

一道学校模拟赛的题目，赛时由于一直在看 [T3（CF633F）](https://www.luogu.com.cn/problem/CF633F)，所以说就牺牲了这道题。发现其实也并不是很难。

后来做完了以后已经成为了最优解，而且是理论时间复杂度的最优解。不知道为什么有人诸如赛时 @[ybh66](luogu://user/1389753) 和 @[o__ll](luogu://user/1226067) 一样打 $O(n^3k^2)$ 的区间 DP，或者是题解区里大部分人打了的 $O(n^3k)$ 的区间 DP，而不懂得把区间 DP 与线性 DP 相结合起来。而我，选择了这样做，而大大提升了复杂度（尤其是在数据随机的情况下）——成为了 $O(nm^2k + n^3)$，而这个 $m$ 是什么后面会提到。

总之，这算是一道十分普通的区间 DP 题，而解法却包罗万象。研究最优解确实是一件很有意思的事情。

其实而言，这个办法优化最大的空间，把 $O(n^2k)$ 优化到了 $O(n^3+mk)$，但大家似乎并不关心除了时间复杂度以外的其他问题。

## 关于题目

好了，说了这么多闲话，现在进入正题。

[题目传送门](https://www.luogu.com.cn/problem/P5189)

### 题目大意

就是给一个数列，如果有一个连续子段数字都一样，而且长度大于等于 $k$ 就可以消除这一个子段。问至少需要插入多少个数才能把这个序列完全消除。

## 解题思路

看到这道题，按照普通的思维，第一时间想到的是二维区间 DP，设 $f_{i, j}$ 表示区间 $[i, j]$ 至少需要插入几个才能消除。分两种情况，一种是分成两段消除，另一个是把等于 $a_i$ 和 $a_j$（当然 $a_i = a_j$）的最后再消除，先计算出中间的该怎么消除。

第一种大家肯定会算，那第二种呢？

我们发现可以先找出来等于 $a_i$ 且等于 $a_j$ 的，然后在它们之间的所有区间，一个一个计算消除它们的答案即可。这里设这个区间个数为 $m$，每个区间的左端点为 $u_i$，右端点为 $v_i$。这种做法时间复杂度为 $O(n^3)$。

但是，你交上去发现，只能得 $30 \frac{}{} pts$，WA。

***

```
5 2
1 2 1 2 1 
```

这个方法错就错在中间的两个区间连起来消除可能会比一一消除更优。而最后要消除的等于 $a_i$ 的部分有可能太多了，反而不需要中间的那些等于 $a_i$ 的数。

比如上面那个样例，如果删两个 $2$ 最后需要插入 $2$ 个数，而删中间的 $1$ 只需要插入 $1$ 个数，可是这种情况是那个解法考虑不了的。

这个解法错就错在第二种情况的求法上，那能不能改善一下呢？

***

考虑线性 DP。设 $g_{i, j}$ 表示前 $r_i$ 个数中，已提前预留好 $j$ 个与 $a_i$ 相等的数，所需要插入数的最小个数。

那么可以得出转移方程：

$$g_{i, j} = \min_{1 \le l < i} g_{l, j - tmp} + f_{l_{l + 1}, r_{i}}$$

然后每次求第二种情况的时候都 DP 一次即可。

现在对了，但是时间复杂度涨到了 $O(n^2m^2k+n^3)$。虽然 $m$ 远远小于 $n$，实际上可以过，但是在极端数据下很悬。

***

我们可以发现，在区间 DP 的时候并不需要每次都再 DP 一遍。对于一个固定的左端点，随着右端点的增大，只会让区间的数量变多，而不会改变前面 DP 出来的值。那么我们可以针对每个左端点都求一遍，而不是每个区间，这样时间复杂度就降到了 $O(nm^2k+n^3)$。而且 $m$ 在数据随机的情况下会远小于 $n$，再加几个剪枝会更明显，所以说时间复杂度应该是十分快的。

***

剪枝其实就是发现在线性 DP 的时候如果往后添加一个区间，这个区间的数相同，而且整个数列没有其它与这个区间的数相同的数了，那么这个区间肯定是得单独处理的。不过发现这个剪枝似乎只提升了 $0.03 MB$ 的空间，没有提升时间。（逃

## 正确代码

```cpp
# include <cstdio>
# include <cstring>

# define min(x, y) (x < y? x: y)
bool flag;
long long n, m, k, lst, tmp, cnt, pre, a[110], u[110], v[110], f[110][110], g[110][110];

int main( ) {
	
	scanf("%lld %lld", &n, &k);
	
	for(long long i = 1; i <= n; i++)
		scanf("%lld", &a[i]);
		
	for(long long i = n; i >= 1; i--) {
		m = 0, lst = i, tmp = 0ll;
		cnt = pre = 1ll, flag = 1;
		for(long long j = i; j <= n; j++) {
			
			f[i][j] = 1e18;
			if(i == j) {
				f[i][j] = k - 1ll;
				continue;
			}
			
			for(long long l = i; l < j; l++)
				f[i][j] = min(f[i][j], f[i][l] + f[l + 1][j]);
			
			if(a[i] != a[j]) {
				flag = 0;
				for(long long l = 0; l <= pre; l++) 
					g[0][l] = 0ll;
				for(long long l = pre + 1; l <= k; l++)
					g[0][l] = (long long)1e18;
				continue;
			}
			
			if(flag == 1)	pre ++;
			if(a[i] != a[j - 1]) {
				u[++ m] = lst + 1;
				v[m] = j - 1;
				if(m == 1)
					v[0] = u[1] - 1;
				cnt = 0;
				for(long long l = 0; l <= k; l++)
					g[m][l] = (long long)1e18;
				for(long long l = 0; l < m; l++)
					for(long long o = 0; o <= k; o++)
						g[m][min(o + u[l + 1] - v[l] - 1, k)] = min(g[m][min(o +
						 u[l + 1] - v[l] - 1, k)], g[l][o] + f[u[l + 1]][v[m]]);
			}
			lst = j, cnt ++;

			if(m == 0) {
				if(pre >= k)
					f[i][j] = 0ll;
				else
					f[i][j] = min(f[i][j], k - pre);
				continue;
			}

			for(long long l = 0; l <= k; l++)
				f[i][j] = min(f[i][j], g[m][l] + (k - l - cnt > 0ll? k - l - cnt: 0ll));
		
		}
	}
	
	printf("%lld\n", f[1][n]);
	
	return 0;
	
}
```

剪枝以后的：

```
# include <cstdio>
# include <cstring>

# define min(x, y) (x < y? x: y)
bool flag;
long long n, m, k, p, lst, tmp, cnt, pre, a[110], u[110], v[110], f[110][110], g[110][110], vis[110], ccc[110];

bool check(long long sss, long long ttt) {
	for(long long i = sss + 1; i <= ttt; i++)
		if(a[i] != a[sss])	return 0;
	if(ccc[a[sss]] != ttt - sss + 1)
		return 0;
	return 1;
}

int main( ) {
	
	scanf("%lld %lld", &n, &k);
	
	for(long long i = 1; i <= n; i++) {
		scanf("%lld", &a[i]);
		ccc[a[i]] ++;
	}
	
	for(long long i = n; i >= 1; i--) {
		lst = i, tmp = p = m = 0;
		cnt = pre = 1ll, flag = 1;
		for(long long j = i; j <= n; j++) {
			f[i][j] = 1e18;
			if(i == j) {
				f[i][j] = k - 1ll;
				continue;
			}
			for(long long l = i; l < j; l++)
				f[i][j] = min(f[i][j], f[i][l] + f[l + 1][j]);
			if(a[i] != a[j]) {
				flag = 0;
				for(long long l = 0; l <= pre; l++) 
					g[0][l] = 0ll;
				for(long long l = pre + 1; l <= k; l++)
					g[0][l] = (long long)1e18;
				continue;
			}
			if(flag == 1)	pre ++;
			if(a[i] != a[j - 1]) {
				u[++ m] = lst + 1;
				v[m] = j - 1;
				if(check(u[m], v[m]))
					vis[m] = 1;
				else
					vis[m] = 0; 
				if(m == 1)
					v[0] = u[1] - 1;
				cnt = 0;
				for(long long l = 0; l <= k; l++)
					g[m][l] = (long long)1e18; 
				for(long long l = 0; l < m; l++) {
					if((vis[l] && !vis[m]) || (vis[m] && l < m - 1))
						continue;
					for(long long o = 0; o <= k; o++)
						g[m][min(o + u[l + 1] - v[l] - 1, k)] = min(g[m][min(o +
						 u[l + 1] - v[l] - 1, k)], g[l][o] + f[u[l + 1]][v[m]]);
				}
			}
			lst = j, cnt ++;
			if(m == 0) {
				if(pre >= k)
					f[i][j] = 0ll;
				else
					f[i][j] = min(f[i][j], k - pre);
				continue;
			}
			for(long long l = 0; l <= k; l++)
				f[i][j] = min(f[i][j], g[m][l] + (k - l - cnt > 0ll? k - l - cnt: 0ll));
		}
	}
	
	printf("%lld\n", f[1][n]);
	
	return 0;
	
}
```
