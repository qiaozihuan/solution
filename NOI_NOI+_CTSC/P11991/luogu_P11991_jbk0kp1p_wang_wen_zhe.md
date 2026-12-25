### 题意

有 $n\in\{4,32,48\}$ 个人，有一个人是父节点，每轮每个人给出一个 01 信息，每个人可以查看一个人提供的信息，要求一种策略使得结束后每个人都可以唯一确定父节点。在此前提下最小化轮数。

### 分析

为方便表述，我们将 $n$ 个人按编号从小到大排列并且首尾相连。

- $n=4,l\le 2$

显然暴力即可，花费轮数 $n-2$。

- $n=32,l\le 8$

注意到 $2(\log(n)-1)=8$，想到可以倍增实现。具体地，第 $i\le4$ 轮每个人给出包括自己的后面的 $2^{i-1}$ 个人是否存在父节点，第 $4<i\le8$ 轮每个人给出包括自己的后面的 $2^{n-i}$ 个人是否存在父节点，每次询问将可能区间减半，显然可以确定父节点。

显然这也可以解决上一个测试点。

- $n=48,l\le 9$

注意到 $n=2^4\times3$，尝试仿照上一个测试点，前 $i\le5$ 轮分别给出后面包括自己的 $2^{i-1}$ 个人的信息，但是第 $5$ 轮询问第 $i$ 个人询问第 $(i+15)\bmod48+1$ 个人（即后面的不包括自己的第 $\frac{n}{3}$ 个人），再结合自己给出的信息，即可将父节点范围确定在一个长度为 $\frac{n}{3}$ 的区间，后面 $4$ 轮仿照上一个测试点的操作即可确定父节点。

### 代码

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,l;
namespace n4
{
	void solve(int fa)
	{
		cout<<fa<<"\n";
		for(int i=1;i<=n;i++)
			for(int j=1;j<=l;j++)
				cout<<(fa==i?"T":"F")<<" "<<(i%n+j-1)%n+1<<(j==l?"\n":" ");
	}
	void main(int n)
	{
		cout<<(l=n-2)<<"\n";
		for(int i=1;i<=n;i++)
			solve(i);
	}
}
namespace n32
{
	void solve(int fa)
	{
		cout<<fa<<"\n";
		vector<vector<bool>>show(l+1,vector<bool>(n+1,0));
		struct info
		{
			int id,l,r;
		};
		vector<vector<info>>p(l+1,vector<info>(n+1,{-1,1,n}));
		show[0][fa]=1;
		for(int i=1;i<=n;i++)
			show[1][i]=fa==i;
		for(int i=2;i<=l/2;i++)
			for(int j=1;j<=n;j++)
				show[i][j]=show[i-1][j]|show[i-1][(j+(1<<i-2)-1)%n+1];
		for(int i=l/2+1;i<=l;i++)
			for(int j=1;j<=n;j++)
				show[i][j]=show[l-i+1][j];
		for(int i=1;i<=n;i++)
			p[0][i].id=i,fa==i?p[0][i].l=p[0][i].r=i:(p[0][i].l=(i+n/2-1)%n+1,p[0][i].r=i==1?n:(i-1));
		for(int i=1;i<=l/2;i++)
			for(int j=1;j<=n;j++)
				p[i][j]=p[i-1][j],
				p[i][j].id=(j+(1<<i-1)-1)%n+1,
				show[i][p[i][j].id]&&!show[i-1][p[i-1][j].id]?
				p[i][j].l=p[i][j].id,p[i][j].r=(p[i][j].l+(1<<i-1)-2)%n+1:0;
		for(int i=l/2+1;i<=l;i++)
			for(int j=1;j<=n;j++)
			{
				p[i][j]=p[i-1][j];
				if((n+p[i][j].r-p[i][j].l+1)%n!=(1<<l-i+1)%n) p[i][j].id=j;
				else
				{
					p[i][j].id=p[i][j].l;
					if(show[i][p[i][j].id]) p[i][j].r=(p[i][j].id+(1<<l-i)-2)%n+1;
					else p[i][j].l=(p[i][j].id+(1<<l-i)-1)%n+1;
				}
			}
		for(int j=1;j<=n;j++)
			for(int i=1;i<=l;i++)
				cout<<(show[i][j]?"T":"F")<<" "<<p[i][j].id<<(i==l?"\n":" ");
	}
	void main(int n)
	{
		cout<<(l=(log2(n)-1)*2)<<"\n";
		for(int i=1;i<=n;i++)
			solve(i);
	}
}
namespace n48
{
	void solve(int fa)
	{
		cout<<fa<<"\n";
		vector<vector<bool>>show(l+1,vector<bool>(n+1,0));
		struct info
		{
			int id,l,r;
		};
		vector<vector<info>>p(l+1,vector<info>(n+1,{-1,-1,n}));
		show[0][fa]=1;
		for(int i=1;i<=n;i++)
			show[1][i]=fa==i;
		for(int i=2;i<=l/2+1;i++)
			for(int j=1;j<=n;j++)
				show[i][j]=show[i-1][j]|show[i-1][(j+(1<<i-2)-1)%n+1];
        for(int i=1;i<=l/2+1;i++)
			for(int j=1;j<=n;j++)
				p[i][j]=p[i-1][j],
				p[i][j].id=(j+(1<<i-1)-1)%n+1;
		for(int i=1;i<=n;i++)
			p[l/2+1][i].id=(i+n/3-1)%n+1,
			show[l/2+1][i]?
			(p[l/2+1][i].l=i,p[l/2+1][i].r=(p[l/2+1][i].l+n/3-2)%n+1):
			show[l/2+1][p[l/2+1][i].id]?
			(p[l/2+1][i].l=(i+n/3-1)%n+1,p[l/2+1][i].r=(p[l/2+1][i].l+n/3-2)%n+1):
			(p[l/2+1][i].l=(i+n/3*2-1)%n+1,p[l/2+1][i].r=(p[l/2+1][i].l+n/3-2)%n+1);
		for(int i=l/2+2;i<=l;i++)
			for(int j=1;j<=n;j++)
				show[i][j]=show[l-i+1][j];
		for(int i=l/2+2;i<=l;i++)
			for(int j=1;j<=n;j++)
			{
				p[i][j]=p[i-1][j];
				if((n+p[i][j].r-p[i][j].l+1)%n!=(1<<(l-i+1))%n) p[i][j].id=j;
				else
				{
					p[i][j].id=p[i][j].l;
					if(show[i][p[i][j].id]) p[i][j].r=(p[i][j].id+(1<<(l-i))-2)%n+1;
					else p[i][j].l=(p[i][j].id+(1<<(l-i))-1)%n+1;
				}
			}
		for(int j=1;j<=n;j++)
			for(int i=1;i<=l;i++)
				cout<<(show[i][j]?"T":"F")<<" "<<p[i][j].id<<(i==l?"\n":" ");
	}
	void main(int n)
	{
		cout<<(l=log2(n/3)*2+1)<<"\n";
		for(int i=1;i<=n;i++)
			solve(i);
	}
}
int main()
{
	cin>>n;
	if(n==4) n4::main(n);
	else if(n==32) n32::main(n);
	else if(n==48) n48::main(n);
}
```
:::
