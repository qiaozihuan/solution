[Problem Link](https://www.luogu.com.cn/problem/P10360)

**题目大意**

> 给定长度为 $n$ 的 01 序列 $x_1\sim x_n$，$m$ 次操作 $(a_i,b_i)$，如果 $x_{a_i}=1,x_{b_i}=0$ 就交换 $x_{a_i}x_{b_i}$。
>
> 一个序列是好的当且仅当最终得到的 $x$ 序列中的 $1$ 恰好构成一个区间。
>
> 对每个 $k$ 求有多少恰有 $k$ 个 $1$ 的 01 序列是好的，答案对 $2$ 取模。
>
> 数据范围：$n\le 35,m\le 1000$。

**思路分析**

朴素暴力就是对于每个 $x$，从前往后维护这个序列，但这样显然不能通过。

考虑减小枚举量，对于一个不被任何操作覆盖的 $x_i$，我们不枚举其取值，只在某个 $a_j=i$ 的时候考虑。

对于一个操作 $a_i,b_i$，分类讨论两个元素当前的取值是否被确定：

- 如果 $x_{a_i},x_{b_i}$ 都被确定，那么直接模拟下一步操作。

- 如果 $x_{a_i},x_{b_i}$ 都未被确定，那么我们发现如果 $x_{a_i}\ne x_{b_i}$，那么转移到下一步操作的时候两个序列会得到相同的结果，因此这种序列对答案的贡献一定是偶数，可以忽略掉。

  因此只要枚举 $x_{a_i}=x_{b_i}=0/1$ 两种情况。

- 如果仅有 $x_{a_i}$ 被确定（另一种对称），如果 $x_{a_i}=0$，说明这次操作无效，可以跳过，否则我们发现：

  - 如果 $x_{b_i}=1$，那么交换后 $x'_{a_i}=x'_{b_i}=1$。
  - 如果 $x_{b_i}=0$，那么交换后 $x'_{a_i}=0,x'_{b_i}=1$。

  因此此时 $x_{b_i}$ 恒为 $1$，$x_{a_i}$ 任取 $0/1$，那么直接把 $x_{b_i}$ 设为已知且值为 $1$，$x_{a_i}$ 设为未知即可。

容易发现只有第二种情况时状态数翻倍，且此时一定消耗两个未知元素，其他操作不消耗未知元素，那么状态总数就是 $\mathcal O(2^{n/2})$ 的。

时间复杂度 $\mathcal O(2^{n/2}(m+n^2))$。

如果 $x_{b_i}=0$，那么交换后 $x'_{a_i}=x'_{b_i}=0$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
#define q(s,i) (s>>i&1)
#define d(i) (1ll<<i)
using namespace std;
const int MAXN=1005;
int n,m,a[MAXN],b[MAXN];
bool ans[40];
void dfs(int i,ll vis,ll col) {
	if(i==m+1) {
		for(int l=0;l<n;++l) {
			int p=n;
			for(int r=l;r<n;++r) if(q(vis,r)&&!q(col,r)) {
				p=r; break;
			}
			for(int r=n-1;r>=l;--r) {
				if(r<p) ans[r-l+1]^=1;
				if(q(vis,r)&&q(col,r)) break;
			}
			if(q(vis,l)&&q(col,l)) break;
		}
		return ;
	}
	if(q(vis,a[i])&&q(vis,b[i])) {
		if(q(col,a[i])&&!q(col,b[i])) col^=d(a[i])^d(b[i]);
		dfs(i+1,vis,col);
	} else if(q(vis,a[i])) {
		if(!q(col,a[i])) dfs(i+1,vis,col); 
		else {
			vis^=d(a[i])^d(b[i]);
			col&=~d(a[i]);
			dfs(i+1,vis,col|d(b[i]));
		}
	} else if(q(vis,b[i])) {
		if(q(col,b[i])) dfs(i+1,vis,col);
		else {
			vis^=d(a[i])^d(b[i]);
			col&=~d(b[i]);
			dfs(i+1,vis,col&(~d(a[i])));
		}
	} else {
		vis|=d(a[i])^d(b[i]);
		dfs(i+1,vis,col);
		dfs(i+1,vis,col|d(a[i])|d(b[i]));
	}
}
signed main() {
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;++i) scanf("%d%d",&a[i],&b[i]),--a[i],--b[i];
	dfs(1,0,0);
	for(int i=1;i<=n;++i) printf("%d ",ans[i]); puts("");
	return 0;
}
```
