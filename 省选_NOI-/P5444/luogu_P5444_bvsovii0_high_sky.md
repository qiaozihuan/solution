# 题解：P5444 [APIO2019] 奇怪装置 题目分析

## 思路

一个想要提高代码效率的想法：找循环节。

题目要求求点对 $(x,y)$，我们不妨看看其循环节是什么。

我们假设有两个时间点 $a,b$，他们所得到的 $(x,y)$ 相同的条件为：

- 首先满足 $a\equiv b\pmod{B}$。
- 其次满足 $a+\left\lfloor\frac{a}{B}\right\rfloor\equiv b+\left\lfloor\frac b B \right \rfloor\pmod{A}$。

利用第一个式子，不妨设 $a<b$，可以假设出 $b=a+kB$，其中 $k$ 是正整数。

转换其下面的式子为：
$$
a+\left\lfloor\frac a B\right\rfloor\equiv a+kB+k+\left\lfloor\frac a B\right\rfloor\pmod{A}
$$
移项得到：
$$
k(B+1)\equiv 0\pmod{A}
$$
根据整除的性质，得到：
$$
x\equiv 0\pmod{\frac{A}{\gcd(A,B+1)}}
$$
当 $x$ 取最小的 $\frac{A}{\gcd(A,B+1)}$ 后，得到最小循环节 $p=xB=\frac{AB}{\gcd(A,B+1)}$。

于是乎我们可以开始分类讨论啦！

### 第一个情况

描述为：$r-l+1\geq p$。

也就是说其已经大于最小循环节了，其中所有的值都可以得到，直接输出 $p$ 即可。

### 第二个情况

首先不难想到离散化（因为不影响）使：
$$
l\leftarrow l\bmod p\\
r\leftarrow r\bmod p
$$
这种情况描述为：$l\leq r$。

此时 $[l,r]$ 这个区间可以取遍。

### 第三个情况

其描述为：$r<l$。

于是得到其可以得到的时间点的区间为 $[0,r]$ 和 $[l,p-1]$。

### 后续

得到这些区间之后就考虑求区间并集的长度即可，这个可以参考[[CSP-S 2024] 超速检测](https://www.luogu.com.cn/problem/P11232)的方法。

主要是将 $l$ 从大到小排序，接着求 $l$ 开始与当前区间是否存在交集然后进行扩张，到了实在不能扩张的时候统计答案即可。

## 代码

时间复杂度 $\mathcal{O}(n\log n)$。

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <stdlib.h>
#include <vector>
#include <set>
#include <map>
#define PII pair<int,int>
#define int long long
#define N 1000006
using namespace std;
int gcd(int a,int b) {
	return b ? gcd(b,a % b) : a;
}
int n,A,B,l[N],r[N];
set<PII> st;
vector<PII> v;
signed main(){
	cin >> n >> A >> B;
	int p = A / gcd(A,B + 1) * B;
	for (int i = 1;i <= n;i ++) {
		int l,r;
		scanf("%lld%lld",&l,&r);
		if (r - l + 1 >= p) return cout << p,0;
		l %= p,r %= p;
		if (l <= r) {
			v.push_back({l,r});
		}
		else {
			v.push_back({0,r}),v.push_back({l,p - 1});
		}
//		for (int i = l;i <= r;i ++)
//			st.insert({(i + i / B) % A,i % B});
//		l[i] = l,r[i] = r;
	}
//	int cnt = 0;
//	for (int i = 0;i < A;i ++)
//		for (int j = 0;j < B;j ++) {
//			
//		}
//	cout << st.size();
	stable_sort(v.begin(),v.end());
	int ans = 0,nl = v[0].first,nr = v[0].second;
	v.push_back({p + 1,0});
	for (int i = 1;i < v.size();i ++) {
		if (nr < v[i].first) {
			ans += nr - nl + 1,nl = v[i].first,nr = v[i].second;
		}
		else nr = max(nr,v[i].second);
	}
	cout << ans;
	return 0;
}
```
