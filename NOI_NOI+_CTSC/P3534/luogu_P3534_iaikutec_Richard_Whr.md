更自然的做法。

总体上还是二分，目标就是 check 相邻两项的绝对值 $\le x$ ，且某个位置为 $0$ 能否实现。

考虑 dp 解决这个问题，设 $f_{i,j}$ 表示第 $i$ 个数为 $j$ 的时候，最小的代价。

应该比较容易就列出转移：

$$f_{i,j} = \min\limits_{k=j-x}^{j+x}\{f_{i-1,k}+a_i-j\}$$。

看到这个 $k \in [j-x,j+x]$ 和整体加一次函数感觉像是凸优化（slope trick)。

考虑归纳证明一定是一段下凸的函数：

第一开始函数是 $x$ 轴正半轴，每次操作相当于：

先向左平移 $x$ 单位，然后把最小值延长为 $2\times x$ 个单位的横线，没有改变凸性。（注意一个细节是当函数长度不足 $x$ 的时候位移长度要取 $\min$）。 

然后将函数 $>a_i$ 的部分截去，没有改变凸性。

最后加了一个斜率为 $-1$，截距为 $a_i$ 的一次函数，没改变凸性。

因此一直是凸函数，证毕。

如何求答案？可以发现如果要求 $a_i=0$ 的话就是最左侧直线的截距，正着扫一遍倒着扫一遍拼合前后缀的答案。 

以上操作可以用最左侧的直线 $(kl,bl)$，最右侧的直线 $(kr,br)$ ，位移标记和截取标记 $[L,R]$，以及斜率变化集合 $\{(x,\Delta)\}$ 维护，具体实现可以看代码。

总复杂度 $O(n\log V)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define x first
#define y second
using namespace std;
const int N=1e6+10,Inf=2e9;
typedef pair<int,int> PII;
int L,R;
int kl,kr,bl,br;
PII q[N];
int hh,tt;
int n,m,mx;
int a[N];
int f[N],g[N];

inline void Init()
{
	L=0,R=Inf;
	kl=kr=bl=br=0;
	hh=0,tt=-1;	
}

inline void shift(int d)
{
	int l=L;
	L=min(L+d,R);
	while(hh<=tt && q[hh].x<=L)
	{
		int x=q[hh].x,y=q[hh].y;hh++;
		bl-=(x-l)*y;
		kl-=y;
	}
	bl-=(L-l)*kl;
	br-=(L-l)*kr;
}

inline void Cut(int Lim)
{
	int r=R;
	R=min(R,Lim+L);
	while(hh<=tt && q[tt].x>=R) 
	{
		int x=q[tt].x,y=q[tt].y;tt--;
		br+=(x-L)*y;
		kr+=y;
	}
}

inline void extend(int d)
{
	if(kr)
	{
		q[++tt]={R,kr};
		br-=(R-L)*kr;
		kr=0;
	}
	R+=d;
	Cut(Inf);
}


inline void Add(int A)
{
	bl+=A,br+=A;
	kl++,kr++;
}

int check(int x)
{
	Init();
	for(int i=1;i<=n;i++)
	{
		int sz=R-L;
		shift(x);
		extend(min(sz,x)+x);
		Cut(a[i]);
		Add(a[i]);
		f[i]=bl;
	}
	Init();
	for(int i=n;i>=1;i--)
	{
		int sz=R-L;
		shift(x);
		extend(min(sz,x)+x);
		Cut(a[i]);
		Add(a[i]);
		g[i]=bl;
	}
	for(int i=1;i<=n;i++)
	{
		int cost=f[i]+g[i]-a[i];
		if(cost<=m) return i;
	}
	return -1;
} 

signed main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i],mx=max(mx,a[i]);
	
	int l=0,r=mx,ans=-1,p=-1;
	while(l<=r)
	{
		int mid=(l+r)/2;
		int x=check(mid);
		if(x!=-1) ans=mid,p=x,r=mid-1;
		else l=mid+1;
	}
	
	cout<<p<<" "<<ans<<"\n";
	return 0;
}
```
