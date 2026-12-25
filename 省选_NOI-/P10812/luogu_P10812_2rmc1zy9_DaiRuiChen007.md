[Problem Link](https://www.luogu.com.cn/problem/P10812)

**题目大意**

> 给定 $1\sim n$ 数轴，每个位置至多经过一次，不可超出 $[1,n]$，每次可以从 $u$ 走到 $u-1,u+1$ 或 $u$ 的因子，求有多少 $n\to 1$ 的路径。
>
> 数据范围：$n\le 5000$。

**思路分析**

如果不存在 $u\to u+1$ 的操作，那么直接 dp 并没有后效性。

如果存在这种操作，我们就要将若干操作合并，我们以每次 $u$ 能使减少的操作为状态分段进行 dp。

即 $f_{u,v}$ 表示当前路径上一步是 $v\to u$，并且 $v>u$ 的方案数。

那么转移要么直接向 $u-1$ 移动成 $f_{u-1,u}$，要么枚举 $x\in[u,v)$ 并转移到 $x$ 的因数上。

我们可以对所有 $u$ 做后缀和，那么每个从 $x$ 向因数移动的所有转移都可以一次性处理掉，那么总转移数是均摊调和的。

时间复杂度 $\mathcal O(n^2\log n)$ 。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5005;
vector <int> fac[MAXN];
int n,MOD,f[MAXN][MAXN];
inline void add(int &x,const int &y) { x=(x+y>=MOD)?x+y-MOD:x+y; }
signed main() {
	scanf("%d%d",&n,&MOD);
	for(int i=1;i<=n;++i) for(int j=i;j<=n;j+=i) fac[j].push_back(i);
	f[n][n+1]=1;
	for(int i=n;i>1;--i) {
		int s=0;
		for(int j=n;j>=i;--j) {
			add(s,f[i][j+1]);
			for(int k:fac[j]) if(k<i) add(f[k][i],s);
		}
		add(f[i-1][i],s);
	}
	int s=0;
	for(int i=1;i<=n+1;++i) add(s,f[1][i]);
	printf("%d\n",s);
	return 0;
}
```
