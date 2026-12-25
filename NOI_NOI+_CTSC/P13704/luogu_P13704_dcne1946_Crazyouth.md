## 分析

**下文中除了位于时间复杂度处的 $\log$ 外均以 $2023$ 为底数。**

原数太大了，考虑令 $y_i=\log\log x_i$，那么当执行 $x_i\leftarrow x_i^{x_j}$ 时，有 $y_i\leftarrow \log\log(x_i^{x_j})=\log_{x_j}+\log\log x_i=y_i+2023^{y_j}$，即 $y_i$ 自增 $2023^{y_j}$。如果将每一个 $y$ 视作一个 $2023$ 进制数，则每次操作相当于某一位加一，并且由于操作数小于 $2023$，每个 $y$ 都不会发生任何进位。这样我们就可以用 vector 存储每个 $y$ 哪些位置上有值，如果某一位值不是 $1$，就存储多次。比如数 $(123)_{2023}$ 的 vector 内应存有 $(3,2,2,1,1,1)$。每次比较的时候从大到小比较这些数就行了。

但是有时候 $y$ 也会非常大，这个时候 vector 从存 $k$ 表示第 $k$ 位有值改为存 $k$ 表示第 $y_k$ 位有值，进行一个递归比较（使用记忆化以加速）。至于修改某个数，可以看做增加一个新的数作为副本，之后的修改和查询将指向该新数。由于每次操作往 vector 中加入一个数后需要排序，总复杂度 $O(n+m^2\log m)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> v[2010];
int now[1010],comp[2010][2010];
int cmp(int x,int y)
{
	if(x==y) return 0;
	if(comp[x][y]<2) return comp[x][y];
	int n=v[x].size(),m=v[y].size();
	for(int i=0;i<min(n,m);i++)
	{
		int c=cmp(v[x][i],v[y][i]);
		if(c) return comp[x][y]=c;
	}
	return comp[x][y]=(n<m?-1:(n==m?0:1));
}
int main()
{
	memset(comp,0x3f,sizeof comp);
	int n,q;
	cin>>n>>q;
	for(int i=1;i<=n;i++) now[i]=i;
	int cnt=n;
	while(q--)
	{
		char opt;
		int x,y;
		cin>>opt>>x>>y;
		if(opt=='!')
		{
			v[++cnt]=v[now[x]];
			now[x]=cnt;
			x=now[x];y=now[y];
			v[x].push_back(y);
			sort(v[x].begin(),v[x].end(),[](int p,int q){return cmp(p,q)>0;});
		}
		else
		{
			int c=cmp(now[x],now[y]);
			cout<<(c<0?'<':(c?'>':'='))<<'\n';
		}
	}
}
