首先发现走到哪个白点都一样，所以可以通过每个白点走到别的白格的最少步数来分类，显然只有两种情况：一步，两步。

不妨将一步就能走到别的白格的点称作 1 类点，其他白点称为 2 类点。

在无法直接抵达终点的情况下，显然相同类型的点的期望步数是一样的，用 $g_1$ 表示一类点的期望步数，用 $g_2$ 表示二类点的期望步数。

先假设能直接到达终点的点都直接走去终点，将这些点的总步数设为 $G$ 。

令 $s$ 为总共的白点数量，$s_1$，$s_2$ 分别为一类点和二类点的个数，显然有：

$$ g_1=\frac{s_1}{s}g_1+\frac{s_2}{s}g_2+\frac{G}{s-s_1-s_2}+1$$

$$ g_2=\frac{s_1}{s}g_1+\frac{s_2}{s}g_2+\frac{G}{s-s_1-s_2}+2$$

二式减一式得

$$g_2-g_1=1$$

将 $g_2=g_1+1$ 代入一式，得

$$
\begin{aligned}
g_1&=\frac{s_1}{s}g_1+\frac{s_2}{s}(g_1+1)+\frac{G}{s-s_1-s_2}+1\\
&=\frac{s_1+s_2}{s}g_1+\frac{s_2}{s}+\frac{G}{s-s_1-s_2}+1\\
\frac{s-s_1-s_2}{s}g_1&=\frac{s_2}{s}+\frac{G}{s-s_1-s_2}+1\\
g1&=(\frac{s_2}{s}+\frac{G}{s-s_1-s_2}+1)\times \frac{s}{s-s_1-s_2}
\end{aligned}
$$

发现有些直接走到终点的白格可能通过走白格的期望步数会更小，把这些格子当成无法直接抵达的白格（也就是直接累加到 $s_1$，$s_2$ 中），更新 $g_1$，再寻找是否有白格可以更优，直到没有白格可以更优时，这时的 $g1$ 加上起点到白格的最短距离减一就是答案。

因为每个点只会被优化一次，所以复杂度是 $O(nm\log nm)$ 的，瓶颈是排序，实际上可以在 bfs 的过程中顺便确定顺序，所以可以 $O(nm)$。

因为我比较懒，所以只打了 $O(nm\log nm)$ 的做法，还喜提最劣解，如果有人用 $O(nm)$ 做法拿了最优解请在评论区告诉我。

Code：

```cpp
#include<bits/stdc++.h>
#define get(i,j) ((i)*m-m+(j))
using ll=long long;
using namespace std;
const int maxn=1e6+5;
char a[maxn];
int n,m;
inline ll gcd(ll x, ll y) {
	if(!y) return x;
	return gcd(y, x % y);
}
struct frac
{
	ll d,v;
	frac(ll _x = 1, ll _y = 0) {
		d = _x, v = _y;
		if(d==0||v==0)d=1;
		ll g = gcd(d,v);
		d /= g, v /= g;
	}
	frac operator +(const frac o)
	{
		return frac(o.d*d,v*o.d+o.v*d);
	} 
	frac operator -(const frac o)
	{
		return frac(o.d*d,v*o.d-o.v*d);
	} 
	frac operator *(const frac o)
	{
		return frac(o.d*d,v*o.v);
	} 
	bool operator <(const frac &o)const
	{
		return v*o.d<d*o.v;
	} 
	bool operator >(const frac &o)const
	{
		return v*o.d>d*o.v;
	} 
}g1,g2,s;
int s1,s2,sb;
int d[15]={0,1,-1,m,-m};
priority_queue<frac>f1,f2;
int dis[maxn],dis1[maxn];
queue<int>q,q1;
int mindis=1e8;
void bfs()
{
	for(int i=1;i<=n*m;i++)dis[i]=1e8;
	dis[n*m]=0;
	while(!q.empty())q.pop();
	while(!q1.empty())q1.pop();
	q.push(n*m);
	while(!q.empty())
	{
		int t=q.front();
		q.pop();
		for(int i=1;i<=4;i++)
		{
			int t1=t+d[i];
			if(t1<=0 || t1>n*m)continue;
			if(d[i]==1 && t1%m==1)continue;
			if(d[i]==-1 && t1%m==0)continue;
			if(dis[t1]>dis[t]+1 && a[t1]!='B')
			{
				dis[t1]=dis[t]+1;
				q.push(t1);
			}
		}
	}
}
void bfs1()
{
	for(int i=1;i<=n*m;i++)dis1[i]=1e8;
	dis1[1]=0;
	while(!q.empty())q.pop();
	while(!q1.empty())q1.pop();
	q.push(1);
	while(!q.empty())
	{
		int t=q.front();
		if(a[t]=='B')
		{
			mindis=dis1[t];
			break;
		}
		q.pop();
		for(int i=1;i<=4;i++)
		{
			int t1=t+d[i];
			if(t1<=0 || t1>n*m)continue;
			if(d[i]==1 && t1%m==1)continue;
			if(d[i]==-1 && t1%m==0)continue;
			if(dis1[t1]>dis1[t]+1)
			{
				dis1[t1]=dis1[t]+1;
				q.push(t1);
			}
		}
	}
}
int main()
{
//	freopen("P11937_4.in","r",stdin);
	int t;
	scanf("%d",&t);
	while(t--)
	{
		scanf("%d%d",&n,&m);
		d[3]=m,d[4]=-m;
		for(int i=1;i<=n;i++)
		{
			scanf("%s",a+(i-1)*m+1);
		}
		sb=0,s1=0,s2=0;
		s=frac(1,0);
		g1=frac(1,0);
		g2=frac(1,0);
		for(int i=1;i<=n*m;i++)if(a[i]=='B')sb++;
		while(!f1.empty())f1.pop();
		while(!f2.empty())f2.pop();
		bfs();
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			if(a[get(i,j)]=='B')
			{
				bool o=1;
				if(i!=1 && a[get(i-1,j)]=='B')o=0;
				if(j!=1 && a[get(i,j-1)]=='B')o=0;
				if(i!=n && a[get(i+1,j)]=='B')o=0;
				if(j!=m && a[get(i,j+1)]=='B')o=0;
				int minn=1e8;
				if(i!=1)minn=min(minn,dis[get(i-1,j)]);
				if(j!=1)minn=min(minn,dis[get(i,j-1)]);
				if(i!=n)minn=min(minn,dis[get(i+1,j)]);
				if(j!=m)minn=min(minn,dis[get(i,j+1)]);
				if(minn!=1e8)
				{
					if(!o)f1.push(frac(1,minn+1));
					else f2.push(frac(1,minn+1));
					s=s+frac(sb,minn+1);
					continue;
				}
				if(!o)s1++;
				else s2++;
			}
		}
		while(1)
		{
			g1=(s+frac(sb,s2)+frac(1,1))*frac(sb-s1-s2,sb);
			g2=g1+frac(1,1); 
			if(!f1.empty() && g1<f1.top())
			{
				s1++;
				frac p=f1.top();
				s=s-(p*frac(sb,1));
				f1.pop();
				continue;
			}
			if(!f2.empty() && g2<f2.top())
			{
				s2++;
				frac p=f2.top();
				s=s-(p*frac(sb,1));
				f2.pop();
				continue;
			}
			break;
		}
		bfs1();
		frac ans=frac(1,0);
		ans=frac(1,mindis)+g1-frac(1,1);
		if(ans>frac(1,dis[1]))
		{
			cout<<dis[1]<<"/1"<<"\n";
		}
		else cout<<ans.v<<"/"<<ans.d<<"\n";
	}
	return 0;
}
```
