[Problem Link](https://www.luogu.com.cn/problem/P10872)

**题目大意**

> 对于两个长度为 $n$ 的 01 串 $S,T$，定义 $f(S,T)$ 表示所有 $S,T$ 的循环同构串中，公共元素最多的一对。
>
> 给定 $S,T$ 中 $1$ 的个数 $x,y$，构造 $S,T$ 使 $S,T$ 最小。
>
> 数据范围：$n\le 5\times 10^5$。

**思路分析**

考虑 $S$ 中 $1$ 的位置 $s_0\sim s_{x-1}$，$T$ 中 $1$ 的位置 $t_0\sim t_{y-1}$。

容易发现偏移量为 $s_i-t_j$ 时，$s_i$ 和 $t_j$ 会产生 $1$ 的贡献。

那么我们就要求 $f_k=\sum [s_i-t_j=k]$ 尽可能平均。

很显然 $f_k$ 的最小值就是 $\left\lceil\dfrac{xy}n\right\rceil$，并且这是容易构造的：

- 取 $s_i=i$，$t_j=-xj\bmod n$，那么 $t_j$ 对 $f_k$ 的贡献就是 $f[xj,x(j+1))$ 区间 $+1$。

  容易证明这就是最平均的构造，如果 $y>\dfrac{n}{\gcd(n,x)}$，那么接着取 $t_j=-xj-1\bmod n\cdots $ 即可。

时间复杂度 $\mathcal O(n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
signed main() {
	ios::sync_with_stdio(false);
	int n,x,y;
	cin>>n>>x>>y;
	string s(n,'0'),t(n,'0');
	cout<<(1ll*x*y+n-1)/n<<"\n";
	for(int i=0;i<x;++i) s[i]='1';
	int z=__gcd(n,x);
	for(int i=0;y;++i) {
		int p=i;
		for(int k=0;k<n/z;++k) {
			++t[(n-p)%n],p=(p+x)%n;
			if(!--y) break;
		}
	}
	cout<<s<<"\n"<<t<<"\n";
	return 0;
}
```
