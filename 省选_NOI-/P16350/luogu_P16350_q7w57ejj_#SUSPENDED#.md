好难啊。本篇文章思路借鉴了[此篇题解](https://www.luogu.com.cn/article/gg7gzu7z)。

对于 $a_i=0$ 我们发现：他要么从前缀中再删去一个，要么从队尾删除。前缀删除不是很好做，但是由于保留的数的个数是不变的，所以我们转化成**一段后缀中选一些数的和的最大值**。

那么删除操作就只有删队尾了，考虑逆推。我们令 $a_i\neq 0$ 的个数为 $m$，$v$ 表示去掉 $a_i=0$ 后的序列 $a$，$f_{i,j}$ 表示后缀 $[i,m]$ 中选 $j$ 个数的最大值。

对于每一个 $v_i$，我们考虑保留还是删除：

- 保留，$f_{i,j}$ 的值就为 $f_{i+1,j-1}+v_i$。
- 删除，那么如果删 $a_i$，那么肯定要先删除 $v_i$ 前面的一段连续数列。假设想删 $v_i$ 必须把 $[i,lst_i]$ 删掉，所以 $f_{i,j}$ 就为 $f_{lst_i+1,j}$。

现在的难点就是如何求 $lst_i$。由定义可得：$lst_i=0$ 表示这个数无法被删除。我们考虑遍历 $a_i$ 并将其加入到 $v$ 时，若 $a_i=0$，找的最右边的 $j$ 使得 $lst_j=0$，那么 $[j+1,m]$ 这一段都可以被删除，那么使用这次 $a_i=0$ 的机会就可以使 $v_j$ 被删除，所以 $lst_j\Leftarrow m$。

时间复杂度是 $O(n^2)$ 的，最大的点 $8$ ms，跑的飞快。
:::success[AC code]
```cpp
const int N=1008;
int n,m,k,ans;
int v[N],lst[N];
int f[N][N];
signed main()
{
	n=read();
	for(int i=1,x;i<=n;i++)
	{
		x=read();
		if(x) v[++m]=x,k++;
		else
		{
			k--;
			int j=m;
			while(j>=1&&lst[j]) j--;
			lst[j]=m;
		}
	}	
	for(int i=1;i<=m+1;i++)
		for(int j=0;j<=k;j++) f[i][j]=-INF;
	f[m+1][0]=0;
	for(int i=m;i>=1;i--) {
		for(int j=1;j<=k;j++) f[i][j]=f[i+1][j-1]+v[i];
		if(lst[i]) for(int j=0;j<=k;j++) f[i][j]=max(f[i][j],f[lst[i]+1][j]);
		ans=max(ans,f[i][k]);
	}
	cout<<ans;
	return 0;
}
```
:::
