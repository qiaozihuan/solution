## 分析

首先 $\max(A)$ 一定在装饰子集里面。那是不是就可以根据这个性质来计数。

因为要让最后装饰子集相同，所以首先所有区间都包含 $\max(A)$。此时所有 $x | \max(A) = \max(A)$ 的点都不重要，删去之后最大的那个值也一定在装饰子集里面。然后继续这么做。

这样我们就可以得到装饰子集里有哪些数了。问题就变成划分区间，使得每个区间都包含这些数的方案数。

考虑先求出整个序列 $A$ 的装饰子集。发现其实根本不需要这么麻烦，因为值域只有 $2\times 10^6$，所以高维后缀和维护一下是否存在 $x$ 的超集就行了。

然后对于每个 $i$，维护 $l_i$ 表示如果 $i$ 是一个区间的右端点，左端点的最大值，使得 $[l_i,i]$ 包含 $A$ 的装饰子集中所有点。这个滑动窗口一下就行了，开个桶。

那么定义 $f_i$ 表示 $i$ 是右端点的时候的方案数，有 $f_{i }= \sum f_j [j < l_i]$。前缀和优化即可。时间复杂度 $O(n+V\log V)$。

然后你会发现暴力也能过，这里给暴力代码。

## 代码

```cpp
const int N = 3e6 + 10, p = 1e9 + 7;
int n, a[N];
bool flg[N];
int cnt[N];
int f[N], s[N];
int b[N], vis[N];

il void solve(){
	n = rd;
	int len = 0;
	U(i, 1, n) a[i] = rd, cnt[i] = a[i];
	sort(cnt + 1, cnt + n + 1);
	int m = unique(cnt + 1, cnt + n + 1) - (cnt + 1);
	D(i, m, 1){
		U(j, i + 1, m){
			if((cnt[i] | cnt[j]) == cnt[j]){
				flg[cnt[i]] = 1;
				break;
			}
		}
		if(flg[cnt[i]] == 0){
			b[++ len] = cnt[i];
		}
	}
	f[0] = 1; s[0] = 1;
	U(i, 1, n){
		U(j, 1, len) vis[b[j]] = 0;
		int fac = 0;
		D(j, i, 1){
			if(!flg[a[j]] && !vis[a[j]]){
				++ fac;
				vis[a[j]] = 1;
			}
			if(fac == len){
				f[i] = s[j - 1];
				break;
			}
		}
		s[i] = (s[i - 1] + f[i]) % p;
	} cout << f[n] << "\n";
	return ;
}
```
