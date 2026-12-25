这题绝对比 T2 难，场上写了一坨没有调过，赛后调了一万年。

不是我怎么没有发现 $k > 5$ 的任何性质直接做的？为啥要专门做 $k \le 5$？？？不是放一起的吗？？？对大众做法表示问号。

### 思路：

看到中位数套中位数相关，一般做法肯定不好做，容易想到经典二分 $mid$，判定最后中位数是否 $\ge mid$，只需要将 $a_i \ge mid$ 的 $i$ 看作 $1$，其它看作 $-1$，此时如果最终答案是 $1$ 则合法。

考虑如何进行 check？问题转化为是否能将序列划分为 $k$ 段，使得和 $\ge 0$ 的段数量至少要有 $\lceil \frac{k}{2} \rceil$ 个（我们称一个段是好的当且仅当和 $\ge 0$）。

显然 $a$ 中 $1$ 的个数至少要有 $\lceil \frac{k}{2} \rceil$ 个，不然不可能凑出这些段；然后有一种显然的划分段方法，我直接选择里面 $\lceil \frac{k}{2} \rceil$ 个 $1$ 单独成段即可，但是这样会有问题，如果这些 $1$ 都不相邻且不是开头结尾的话，会将序列断成 $2\lceil \frac{k}{2} \rceil + 1$ 个段，是肯定 $>k$ 的。

所以我们需要使得减少 $(2\lceil \frac{k}{2} \rceil + 1) - k$ 个空隙，具体的，对 $k$ 的奇偶进行分讨。

#### Case 1：$k$ 为偶数

这种情况较为简单，只需要减少一个空隙即可。

即我们需要使得至少有一个段在开头或者结尾，或者存在相邻两个段都是好的，于是对这些情况进行分讨，判定是否存在这种情况且合法：

- $[1, Mnr]$：即最靠左的好区间，要求剩下 $1$ 个数 $\ge \frac{k}{2} - 1$。

- $[Mxl, n]$：即最靠右的好区间，要求剩下 $1$ 个数 $\ge \frac{k}{2} - 1$。

- $[l, mid], (mid, r]$：即选择两个相邻的段，要求剩下 $1$ 个数 $\ge \frac{k}{2} - 2$。

前面两个情况是好处理的，对于第三种情况，考虑枚举 $mid$，那么我们要找到以 $mid$ 为右端点的左端点最大好区间和以 $mid + 1$ 为左端点的右端点最小好区间；令 $s$ 为 $a$ 的前缀和，那么要满足：

$$s_{l - 1} \le s_{mid} \le s_r$$

于是显然的，我们只需要找出一个位置 $pre_i, nxt_i$ 表示上一个小于等于 $s_i$ 的位置和下一个大于等于 $s_i$ 的位置；那么对于一个 $mid$，它对应的区间是 $[pre_{mid} + 1, mid], (mid, nxt_{mid}]$，相当于 $[pre_{mid} + 1, nxt_{mid}]$ 大段，那么只要区间外 $1$ 个数 $\ge \frac{k}{2} - 2$ 就有解。

这是 $O(n)$ 的。

#### Case 2：$k$ 为奇数

这种情况较为复杂，我们需要减少两个空隙。

一样进行分讨：

- $[1, Mnr], [Mxl, n]$：选开头结尾两个。

- $[1, Mnr], [l, mid], (mid, r]$：选开头一个加中间一对相邻的。

- $[l, mid], (mid, r], [Mxl, n]$：选中间一对相邻的加结尾一个。

- $[l, mid], (mid, r], [L, Mid], (Mid, R]$：选中间两对相邻的段。

- $[l, midl], (midl, midr], (midr, r]$：选中间连续三个相邻的段。

前面三种比较简单，对于第四种，相当于我们有若干 $[l_i, r_i]$ 区间（表示一对相邻的整个大段），选择两个不交的且区间外 $1$ 的个数有限制；显然，考虑通过 $[l_i, r_i]$ 预处理出 $mnr_i, mxl_i$ 表示 $i$ 分别为左右端点时对应的最小/大的另一个端点。

那么直接从左到右扫一遍，维护 $1 \sim x$ 中右端点 $<x$ 的区间中 $1$ 的个数最小值，然后到 $x$ 考虑用 $[x, mnr_x]$ 和前面接上即可。

对于第五种，考虑枚举 $midl$，显然 $l$ 是 $pre_{midl} + 1$，后面要满足 $s_{midl} \le s_{midr} \le s_r$，看起来好像直接找 $nxt_{midl}$ 就是对的，因为这样可以使得对 $s_r$ 的限制尽可能小。

但是你写了后发现会出现问题，例如 $101001$，显然可以划分 $(10)(10)(01)$，但是如果直接找 $nxt_{midl}$ 的话是 $(10)(1)001$，后面 $001$ 就无法划分了；这是为什么？

> 显然由于 $|s_i - s_{i - 1}| = 1$，所以 $s$ 在折现，如果从 $s_{midl}$ 开始，第一步往下走后，后面出现 $\ge s_{midl}$ 的时候一定是 $= s_{midl}$ 的，此时限制是最小的。  
> 但是如果第一步就往上走，后面限制是 $\ge s_{midl} + 1$，可能找不到，那怎么办？此时如果第二步是 $0$ 的话，我们钦定 $(10)$ 为段，此时后面的限制就是 $\ge s_{midl}$ 了。

于是我们做到了 $O(n)$ 的 check。

------

总时间复杂度为 $O(n \log n)$，细节特别多。

### 完整代码：

```cpp
#include <bits/stdc++.h>
#define fi first


#define se second


#define lowbit(x) x & (-x)


using namespace std;

void init(int c, int t);
int median(int n, int k, std::vector<int> a);
void init(int c, int t){
	
}
const int N = 1e6 + 10;
int n, k, top;
int a[N], s[N], p[N], nxt[N], pre[N], stk[N], mnr[N], mxl[N];
inline bool check(int mid){
//	cerr << "Yes\n";
	top = 0; 
	int c1 = 0;
	for(int i = 1; i <= n + 5; ++i){
		nxt[i] = mnr[i] = n + 1;
		pre[i] = -1, mxl[i] = 0;
		s[i] = p[i] = 0;
	}
	stk[++top] = 0;
	for(int i = 1; i <= n; ++i){
		s[i] = s[i - 1] + (a[i] < mid ? -1 : 1);
		p[i] = p[i - 1] + (a[i] >= mid);
		c1 += (a[i] >= mid);
		while(top && s[i] >= s[stk[top]]){
			nxt[stk[top]] = i;
			--top;
		}
		stk[++top] = i;
	}
	p[n + 1] = p[n], s[n + 1] = s[n];
	top = 0;
	for(int i = n; i >= 0; --i){
		while(top && s[i] <= s[stk[top]]){
			pre[stk[top]] = i;
			--top;
		}
		stk[++top] = i;
	}
//	cerr << c1 << '\n';
	if(c1 < ((k + 1) >> 1))
	  return 0;
	int Mnr = 0, Mxl = 0;
	for(int i = 1; i <= n; ++i){
		if(s[i] >= 0){
			Mnr = i;
			break;
		}
	}
	for(int i = n; i >= 1; --i){
		if(s[n] - s[i - 1] >= 0){
			Mxl = i;
			break;
		}
	}
	for(int i = 1; i <= n; ++i){
		if(pre[i] != -1 && nxt[i] != n + 1){
			int l = pre[i] + 1, r = nxt[i];
			// [l, i], (i, r]
			mnr[l] = min(mnr[l], r);
			mxl[r] = max(mxl[r], l); 
//			for(int i = l; i <= r; ++i)
//			  cerr << (a[i] >= mid) << ' ';
//			cerr << '\n';
//			cerr << l << ' ' << i << ' ' << r << ' ' << (pre[n] - pre[l == 1 ? 0 : l - 2]);
			if(k & 1){
				if(l == 1 && c1 - p[r + 1] >= (k >> 1) - 2)
				  return 1;
				if(r == n && c1 - (p[n] - p[l == 1 ? 0 : l - 2]) >= (k >> 1) - 2)
				  return 1; 
			}
//			cerr << l << ' ' << i << ' ' << r << '\n';
		}
	}
//	for(int i = 1; i <= n; ++i)
//	  if(a[i] >= mid)
//	    nxt[i] = i;
//	cerr << Mnr << ' ' << Mxl << ' ' << c1 << ' ' << pre[78] << '\n';
	if(k % 2 == 0){
		if(((c1 - p[Mnr + 1] >= (k >> 1) - 1) && Mnr) || ((c1 - (p[n] - p[Mxl == 1 ? 0 : Mxl - 2]) >= (k >> 1) - 1) && Mxl))
		  return 1;
		if(k == 2)
		  return 0;
		for(int i = 1; i <= n; ++i)
		  if(mnr[i] != n + 1 && c1 - (p[mnr[i] + 1] - p[i == 1 ? 0 : i - 2]) >= (k >> 1) - 2)
		    return 1;
		return 0;
	}
	else{
		if(Mnr && Mxl && Mnr + 1 < Mxl - 1 && (c1 - p[Mnr + 1] - (p[n] - p[Mxl == 1 ? 0 : Mxl - 2])) >= (k >> 1) - 2)
		  return 1;
		if(Mnr && nxt[Mnr] != n + 1 && (c1 - p[nxt[Mnr] + 1]) >= (k >> 1) - 2)
		  return 1;
//		cerr << pre[Mxl - 1] << '\n';
		if(Mxl && pre[Mxl - 1] != -1 && (c1 - (p[n] - p[pre[Mxl - 1] ? pre[Mxl - 1] - 1 : 0])) >= (k >> 1) - 2)
		  return 1;
		if(k >= 5){
			if(Mnr){
				int mn = 1e9;
				for(int i = Mnr + 2; i <= n; ++i)
				  if(mnr[i] != n + 1)
					mn = min(mn, p[mnr[i] + 1] - p[i == Mnr + 2 ? i - 1 : i - 2]);
				if(c1 - p[Mnr + 1] - mn >= (k >> 1) - 2)
				  return 1;
			}
			if(Mxl){
				int mn = 1e9;
				for(int i = Mxl - 2; i >= 1; --i)
				  if(mxl[i])
				    mn = min(mn, p[i == Mxl - 2 ? i : i + 1] - p[mxl[i] == 1 ? 0 : mxl[i] - 2]);
				if(c1 - (p[n] - p[Mxl == 1 ? 0 : Mxl - 2]) - mn >= (k >> 1) - 21)
				  return 1;
			}			
		}
		if(k >= 7){
			int mn = 1e9;
			for(int i = 1; i <= n; ++i){
				if(i > 3){
					int j = i - 3;
					if(mxl[j])
					  mn = min(mn, p[j + 1] - p[mxl[j] == 1 ? 0 : mxl[j] - 2]);
				}
				int t = mn;
				if(i > 2 && mxl[i - 2])
				  t = min(t, p[i - 2] - p[mxl[i - 2] == 1 ? 0 : mxl[i - 2] - 2]);
				if(mnr[i] != n + 1){
					int w = p[mnr[i] + 1] - p[i - 2];
//					cerr << i << ' ' << w << ' ' << t << ' ' << c1 - w - t << '\n';
					if(c1 - w - t >= (k >> 1) - 2)
					  return 1;
				}
			}			
		}
		if(k >= 5){
//			cerr << "Yes\n";
			for(int i = 1; i <= n; ++i){
//				if(nxt[i - 1] != n + 1){
//					int j = nxt[i];
//					if(a[j + 1] >= mid && a[j + 2] < mid && j + 3 <= n){
//						if(nxt[j + 2] != n + 1){
//							int l = nxt[j + 2];
////							cerr << i << ' ' << j << ' ' << l << '\n';
//							if(c1 - (p[l + 1] - p[i == 1 ? 0 : i - 2]) >= (k >> 1) - 2)
//							  return 1;
//						}
//					}
//					if(nxt[j] != n + 1){
//						int K = nxt[j];
//						if(nxt[K] != n + 1){
//							int l = nxt[K];
////							cerr << i << ' ' << j << ' ' << k << ' ' << l << ' ' << c1 << ' ' << (k >> 1) - 2 << '\n';
//							if(c1 - (p[l + 1] - p[i == 1 ? 0 : i - 2]) >= (k >> 1) - 2)
//							  return 1;
//						}
//					}	
//				}
//				if(a[i] >= mid && a[i + 1] < mid && i + 2 <= n){
//					if(a[i + 2] >= mid && a[i + 3] < mid && i + 4 <= n){
//						if(nxt[i + 3] != n + 1){
//							int l = nxt[i + 3];
//							if(c1 - (p[l + 1] - p[i == 1 ? 0 : i - 2]) >= (k >> 1) - 2)
//							  return 1;							
//						}	
//					}
//					if(nxt[i + 1] != n + 1){
//						int j = nxt[i + 1];
//						if(nxt[j] != n + 1){
//							int l = nxt[j];
//							if(c1 - (p[l + 1] - p[i == 1 ? 0 : i - 2]) >= (k >> 1) - 2)
//							  return 1;								
//						}
//					}
//				}
				if(pre[i] == -1 || nxt[i] == n + 1)
				  continue;
//				cerr << i << ' ' << a[i + 1] << ' ' << a[i - 1] << '\n';
				int L = pre[i];
				int md = nxt[i];
//				cerr << md << ' ' << nxt[md] << '\n';
				if(a[i + 1] >= mid && a[i + 2] < mid && i + 3 <= n){
//					cerr << i << ' ' << L << ' ' << '\n';
					int R = nxt[i + 2];
					if(R == n + 1)
					  continue;
//					cerr << "Yes " << (p[R + 1] - p[L == 0 ? 0 : L - 1]) << '\n';
					if(c1 - (p[R + 1] - p[L == 0 ? 0 : L - 1]) >= (k >> 1) - 2)
					  return 1;		
//					cerr << "No\n";
				}
				if(nxt[md] == n + 1)
				  continue;
				int R = nxt[md];
				if(c1 - (p[R + 1] - p[L == 0 ? 0 : L - 1]) >= (k >> 1) - 2)
				  return 1;
			}
		}
	}
	return 0;
}
int median(int _n, int _k, std::vector<int> _a){
	n = _n, k = _k;
//	cerr << n << ' ' << k << '\n';
	for(int i = 1; i <= n; ++i)
	  a[i] = _a[i - 1];
//	cerr << check(430721);
//	exit(0);
	int l = 1, r = n, ans = 0;
	while(l <= r){
		int mid = (l + r) >> 1;
		if(check(mid)){
			ans = mid;
			l = mid + 1;
		}
		else
		  r = mid - 1;
	}
	for(int i = 1; i <= n; ++i)
	  a[i] = 0;
	return ans;
}
//signed main() {
//	freopen("median17.in", "r", stdin);
////	freopen("median17.out", "w", stdout);
//    int c, t;
//    std::cin >> c >> t;
//    init(c, t);
//    for (int _ = 0; _ < t; _++) {
//        int n, k;
//        std::cin >> n >> k;
//        std::vector<int> a(n);
//        for (int i = 0; i < n; i++) std::cin >> a[i];
//        std::cout << median(n, k, a) << '\n';
//    }
//    return 0;
//}
///*
//0 1
//20 19
//6 3 7 13 18 16 19 1 20 2 9 15 17 14 11 5 4 12 10 8
//*/
```
