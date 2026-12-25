[Problem Link](https://www.luogu.com.cn/problem/P11025)

**题目大意**

> 给定 $(n+1)\times (m+1)$ 的网格图，构造一棵生成树，使得任意切掉某一行或某一列的边后，剩余连通块数量最大值最小。
>
> 数据范围：$n,m\le 1000$。

**思路分析**

先考虑答案至少为 $\left\lceil \dfrac{(n+1)(m+1)-1}{n+m}\right\rceil=\left\lceil \dfrac{nm}{n+m}\right\rceil+1$，不妨记 $k=\left\lceil \dfrac{nm}{n+m}\right\rceil$。

看到 $+1$ 我们可以想到对最后一行一列的点全部连起来，只要考虑剩余的 $n\times m$ 个点。

我们观察发现：如果每个点都在他右边和下面的点中恰好选一个点相连，那么一定可以生成树，这是因为一个环一定要有一个拐点同时向右和向下连边。

那么我们只要让每一行向下的边数和每一列向右的边数尽可能平均即可。

可以对每一行都选 $k$ 条边向下，为了让每一列剩余向右的边数量尽可能平均，我们在第 $i$ 行取 $[ik\bmod n,(i+1)k\bmod n)$ 范围内的边向下即可。

容易证明这个构造的答案就是 $k+1$。

时间复杂度 $\mathcal O(nm)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1005;
bool f[MAXN][MAXN];
signed main() {
	ios::sync_with_stdio(false);
	int n,m; cin>>n>>m;
	int k=(n*m-1)/(n+m)+1;
	for(int i=0,j=0;i<n;++i) for(int o=0;o<k;++o) f[i][j]=true,j=(j+1)%m;
	for(int i=0;i<n;++i) {
		for(int j=0;j<m;++j) cout<<"o"<<(f[i][j]?"  ":"--");
		cout<<"o\n";
		for(int j=0;j<m;++j) cout<<(f[i][j]?"|":" ")<<"  ";
		cout<<"|\n";
	}
	for(int i=0;i<m;++i) cout<<"o--";
	cout<<"o\n";
	return 0;
}
```
