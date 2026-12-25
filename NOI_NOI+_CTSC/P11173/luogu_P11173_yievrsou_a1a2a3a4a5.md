把矩阵看成邻接表，我们发现每个位置填什么不重要只要乘个 $a$ 的系数，有环无权，这个东西就是 DAG 上计数，且按最长链长度计数。

最长链长度的话我们直接按深度 DP。  
$f_{i,x,y}$：进行到第 $i$ 层，使用了 $x$ 个点，$y$ 个点在第 $i$ 层的方案数。  
从上往下 DP。  
$$f_{i,x,y}=f_{i-1,x-y,p}C_x^y(a^p-1)^y(a^{x-y-p})^y$$  
组合数是重新排列。  
后面第一个系数是枚举第 $i$ 层每个点和 $i-1$ 层的连边情况，因为至少要连接一个所以要减去都没连的情况。  
最后一个系数是枚举第 $i$ 层每个点和 $[1,i-2]$ 层的每个点连边情况。

$$ans=\sum_i i \sum_p f_{i,n,p}$$

这里是 $O(n^4)$。

---

发现转移式子根本就没有 $i$ 的事情，所以直接：

$$g(x,y)=\sum_i f(i,x,y)$$

> 设 $T=C_x^y(a^p-1)^y(a^{x-y-p})^y$。

$$g(x,y)=\sum_i f_{i-1,x-y,p}T$$

$$g(x,y)=T g_{x-y,p}$$

然后统计答案的时候：

$$ans=\sum_p \sum_i i f_{i,n,p}$$

$$h(x,y)=\sum_i i f(i,n,p)$$

$$h(x,y)=\sum_i i f_{i-1,x-y,p}C_x^y(a^p-1)^y(a^{x-y-p})^y$$

$$h(x,y)=\sum_i (i-1) f_{i-1,x-y,p}T + \sum_i f_{i-1,x-y,p}T$$

$$h(x,y)=h(x,y,p)T + g(x-y,p)T$$

$$ans=\sum_p h(n,p)$$

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int mo=202407031,QAQ=610;
ull sr;
int n,a,c[QAQ][QAQ],cf[QAQ*QAQ],val[QAQ][QAQ],g[QAQ][QAQ],h[QAQ][QAQ];
void cs()
{
	c[0][0]=1;
	for(int i=1;i<=n;i++)
	{
		c[i][0]=c[i][i]=1;
		for(int j=1;j<i;j++) c[i][j]=(c[i-1][j-1]+c[i-1][j])%mo;
	}
	cf[0]=1;
	for(int i=1;i<=n*n;i++) cf[i]=cf[i-1]*a%mo;
	for(int i=0;i<=n;i++)
	{
		val[i][0]=1;
		for(int j=1;j<=n;j++) val[i][j]=val[i][j-1]*(cf[i]-1)%mo;
	}
}
inline void jia(int &x,int y) {x=(x+y)%mo;}
signed main()
{
	cin>>n>>sr,a=sr%mo;
	cs();
	for(int i=1;i<=n;i++) g[i][i]=h[i][i]=1;
	for(int x=1;x<=n;x++)
	{
		for(int y=1;y<=x;y++)
		{
			for(int p=1;p<=x-y;p++)
			{
				int cab=c[x][y]*val[p][y]%mo*cf[y*(x-y-p)]%mo;
				jia(g[x][y],g[x-y][p]*cab);
				jia(h[x][y],cab*h[x-y][p]%mo+cab*g[x-y][p]%mo);
			}
		}
	}
	int ans=0;
	for(int p=1;p<=n;p++) jia(ans,h[n][p]);
	cout<<(ans+mo)%mo;
	return 0;
}
```
