## 前言
本题解差点成为我为数不多没有前言的题解。
# Solution
（下文中 $n,m$ 定义与题目相反）

假如说每种零件只有一个车间加工，这道题就太简单了：假设选中的位置为 $p$，答案显然是 $\sum \limits^{n}_{i=1}(p-x_i)^2$，这显然是一个关于 $p$ 的二次函数（多个二次函数相加仍然是至多二次函数）而且开口向上，可以用顶点公式（$x=\frac{-b}{2a}$）迅速求出最小值。

问题是每种零件有很多个车间加工，意味着不同的位置会有不同的函数，怎么办呢？

但是，注意到只有跨过“某一对相邻的加工同一种零件的车间”的中点的时候，这个零件的贡献会从一个二次函数变成另一个二次函数，这样的变化总共只有 $O(n)$ 次，换句话说，**这是一个分 $O(n)$ 段，每段都是二次函数的分段函数**。

那我们分别计算每个分段的最小值就好了，注意顶点不一定在区间中，此时取到最小值的位置是区间的某个端点。

把变化位置存进 `vector`，从前往后扫描即可，注意变化点由于是中点，坐标不一定是整数，考虑所有坐标乘 $2$ 以解决。

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 600805
int n,m,x[N],p[N],i,j;
double a,b,c,ans=1e17,anp;
double f(double x)
{
	return x*x*a+x*b+c;
}
vector<int> col[N],pl[N],mi[N];
int main()
{
	cin>>m>>n>>x[0]>>p[1];col[p[1]].push_back(0);
	for(i=2;i<=n;i++) cin>>x[i]>>p[i],x[i]=(x[i]-x[0])*2,col[p[i]].push_back(x[i]);
	for(i=1;i<=m;i++)
	{
		pl[0].push_back(col[i][0]);
		for(j=0;j<col[i].size()-1;j++)
		{
			int mid=(col[i][j]+col[i][j+1])/2;
			mi[mid].push_back(col[i][j]),pl[mid].push_back(col[i][j+1]);
		}
	}
	double l=0;
	for(i=0;i<=x[n];i++)
	{
		if(i&&(pl[i].size()||mi[i].size())||i==x[n])
		{
			double r=i;
			double mid=(-b/2.0/a);
			if(mid<l)
			{
				if(ans>f(l)) ans=f(l),anp=l;
			}
			else if(mid>r) 
			{
				if(ans>f(r)) ans=f(r),anp=r;
			}
			else
			{
				if(ans>f(mid)) ans=f(mid),anp=mid;
			}
		}
		for(auto x:pl[i])
			a+=1.0,b-=2*x,c+=1ll*x*x;
		for(auto x:mi[i])
			a-=1.0,b+=2*x,c-=1ll*x*x;
	}
	printf("%.4f",anp/2.0+double(x[0]));
}
```
# The End.
