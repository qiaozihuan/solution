### [P6604 [HNOI2016] 序列 加强版](https://www.luogu.com.cn/problem/P6604)

求出区间最小值，位置为 $m$ 那么把询问的合法子区间分为三种：

1. 左端点在 $[l,m]$，右端点在 $[m,r]$。
2. 左端点在 $[l,m)$，右端点在 $[l,m)$。
2. 左端点在 $(m,r]$，右端点在 $(m,r]$。

一共三种情况，容易发现，第一种情况最好算，因为一定会经过最小值 $a_m$ 所以这些区间的总贡献是 $(m-l+1)\times(r-m+1)\times a_m$。

类比的考虑 $2,3$ 部分。

设 $f_i$ 表示右端点是 $i$，左端点是 $[1,i]$ 范围的子区间权值和。

那么考虑 $\sum\limits_{i=m+1}^{i\le r}f_i$ 这玩意包含了左端点在 $[1,r]$ 右端点在 $(m,r]$。但是这样的话会存在左端点在 $[1,m)$ 右端点在 $(m,r]$ 的不合法区间，然后你会惊讶的发现，这些区间的权值恰好为 $f_m$，因为对于任何一个左端点在 $(m,r]$ 右端点在 $[1,m)$ 的子区间，一定会经过 $a_m$ 又因为 $a_m$ 是 $[l,r]$ 的最小值，所以任何一个 $[i,m]$ 区间和 $[i,j](j\in (m,r])$ 区间来说，最小值一定是相同的。

然后对于每个 $i$ 会恰好剩下左右端点都在 $(m,r]$ 的子区间。

对于 $[l,m)$ 来说，操作和 $(m,r]$ 效果是一样的，只不过是反过来罢了。

### CODE
```cpp
#include<bits/stdc++.h>
#define N 1000005
#define int long long
using namespace std;
int read()
{
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int n,q,a[N],st[25][N],f[N],g[N],tp,awa;
int get(int l,int r)
{
	int len=__lg(r-l+1);
	int x=st[len][l],y=st[len][r-(1<<len)+1];
	if(a[x]<a[y])return x;
	return y;
}
stack<int> t;
namespace gen{
	typedef unsigned long long ull;
	ull s,a,b,c,lastans=0;
	ull rand(){
		return s^=(a+b*lastans)%c;
	}
};
signed main()
{
	n=read();q=read();tp=read();
	for(int i=1;i<=n;i++)
	{
		a[i]=read();
		st[0][i]=i;
	}
	if(tp)
	{
		gen::s=read();
		gen::a=read();
		gen::b=read();
		gen::c=read();
	}
	for(int i=1;i<=19;i++)
	{
		for(int j=1,x,y;j<=n;j++)
		{
			x=st[i-1][j];
			y=st[i-1][j+(1<<(i-1))];
			if(a[x]<a[y])st[i][j]=x;
			else st[i][j]=y;
		}
	}
	a[0]=-1000000001;
	a[n+1]=-1000000001;
	t.push(0);
	for(int i=1;i<=n;i++)
	{
		while(a[t.top()]>a[i])t.pop();
		f[i]=f[t.top()]+(i-t.top())*a[i];
		t.push(i);
	}
	while(t.size())t.pop();
	t.push(n+1);
	for(int i=n;i>=1;i--)
	{
		while(a[t.top()]>a[i])t.pop();
		g[i]=g[t.top()]+(t.top()-i)*a[i];
		t.push(i);
	}
	for(int i=1;i<=n;i++)f[i]=f[i-1]+f[i];
	for(int i=n;i>=1;i--)g[i]=g[i+1]+g[i];
	int l,r;
	while(q--)
	{
		if(tp)
		{
			l=gen::rand()%n+1;
			r=gen::rand()%n+1;
			if(l>r)swap(l,r);
		}
		else l=read(),r=read();
		int s=get(l,r),ans=0;
		ans=(s-l+1)*(r-s+1)*a[s];
		ans+=f[r]-f[s]-(f[s]-f[s-1])*(r-s);
		ans+=g[l]-g[s]-(g[s]-g[s+1])*(s-l);
		awa^=ans;
		gen::lastans=ans;
	}
	cout<<awa<<"\n";
	return 0;
}
```
