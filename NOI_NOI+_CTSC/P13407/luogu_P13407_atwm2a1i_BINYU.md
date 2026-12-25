先转化答案为 Push 操作次数乘 2 加 $n$，则只需让 Push 操作最少。

我们将 Push 操作转化为一棵树，则题目转化为：构造一棵树，每个点上有 A,B,C 中一个字符，按 dfn 序遍历整棵树，在一个点时可以打印若干次字符，问打印出 $S$ 的最小节点数。

可以发现有一些情况是不优的：

1. $c_{f_u} = c_u$，可以把 $u$ 的儿子接到 $f_u$ 上面，再删除 $u$，答案少一。

2. $c_{f_{f_u}} = c_u$，把 $f_u$ 拆成两个点，再把 $u$ 的儿子接在 $f_{f_u}$ 上，删去 $u$，答案不变。

![](https://cdn.luogu.com.cn/upload/image_hosting/p9u4ank3.png)

所以只需统计所有满足 $\forall u,c_u \neq c_{f_{u}} \neq c_{f_{f_u}}$ 的树，即 $c_u = c_{f_{f_{f_u}}}$。

定义 $f_{i,j,k}$ 表示打印完了前 $i$ 个字符，现在的链长度为 $n$，$c_{f_u} = k$ 的最少节点数，则 $c_u = s_i$，$c_{f_{f_u}}$ 也是已知的。

则有转移

$$
\begin{cases}
f_{i+1,j+1,c_u} = \min(f_{i+1,j+1,c_u},f_{i,j,k} + 1) & s_{i+1} = c_{f_{f_u}}\\

f_{i+1,j-2,c_u} = \min(f_{i+1,j-2,c_u},f_{i,j,k}) & s_{i+1} = c_{f_{f_u}}\\

f_{i+1,j-1,c_{f_{f_u}}} = \min(f_{i+1,j-1,c_{f_{f_u}}},f_{i,j,k}) & s_{i+1} = c_{f_u}\\

f_{i+1,j,k} = \min(f_{i+1,j,k},f_{i,j,k}) & s_{i+1} = c_u\\

\end{cases}

$$

注意特判一下 $j=1$ 的情况，时间复杂度 $O(Tn^2)$，空间复杂度 $O(n^2)$，使用滚动数组优化至 $O(n)$。

代码（和上文实现略有不同）：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 7000;
const char C[6][4] = {{'A','B','C'},{'B','A','C'},{'B','C','A'},{'A','C','B'},{'C','A','B'},{'C','B','A'}};
int n;
int f[N + 5][6],g[N + 5][6];
void Max(int &a,int b)
{
	if(a < b)a = b;
}
char c[N + 5];
void solve()
{
	scanf("\n%s",c + 1);
	int n = strlen(c + 1);
	memset(f,-0x3f,sizeof(f));
	f[0][0] = f[0][1] = f[0][2] = f[0][3] = f[0][4] = f[0][5] = 0;
	int mx = 0;
	for(int i = 1,m = 0;i <= n;i++)
	{
		for(int j = 0;j <= m;j++)
			for(int p = 0;p < 6;p++)g[j][p] = f[j][p];
		int _m = m;
		for(int j = 0;j <= m;j++)
		{
			for(int p = 0;p < 6;p++)
			{
				if(g[j][p] < 0)continue;
				if(c[i] == C[p][0])
				{
					if(j >= 3)Max(f[j - 2][(p + 2) % 6],g[j][p] + 1);
					Max(f[j + 1][(p + 2) % 6],g[j][p]);
					_m = max(_m,j + 1);
				}
				else if(c[i] == C[p][1])
				{
					if(j >= 2)Max(f[j - 1][(p + 4) % 6],g[j][p] + 1);
				}
				else if(c[i] == C[p][2])
				{
					if(j >= 1)Max(f[j][p],g[j][p] + 1);
				}
			}
		}
		m = _m;
		f[1][0] = f[1][1] = max(f[1][0],f[1][1]);
		f[1][2] = f[1][5] = max(f[1][2],f[1][5]);
		f[1][4] = f[1][3] = max(f[1][4],f[1][3]);
	}
	for(int j = 0;j <= n;j++)
		for(int p = 0;p < 6;p++)mx = max(mx,f[j][p]);
	cout<<n + (n - mx) * 2<<"\n";
}
int main()
{
	int t;
	scanf("%d",&t);
	for(int i = 1;i <= t;i++)
		cout<<"Case #"<<i<<": ",solve();
}
```
