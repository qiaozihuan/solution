::::info[闲话]

校内模拟赛一场四道紫，这是 T3，没看空间限制写了可持久化二维线段树全部 MLE，于是写篇题解纪念 ~~，所以好心人可以帮我卡一卡空间吗~~。

::::

很板的一道[整体二分](https://oi-wiki.org/misc/parallel-binsearch/)，整体二分过程中用二维树状数组维护当前每个农场区域内有多少的小麦即可，时间复杂度 $O(\sum p \log n \log m \log T)$。

注意整体二分得到的答案是在某一天时**无法盈利**，所以输出时答案要减一。

# 代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=1e5+5,M=505,K=5e4+5;
struct Query
{
	bool op;
	int x,y,X,Y,id;
	LL val;
}q[N+K],q1[N+K],q2[N+K],b[N];
int n,m,Q,T,tot,ans[K];
LL tree[M][M];
int lowbit(int x)
{
	return x&-x;
}
void add(int x,int y,int k)
{
	while(x<=n)
	{
		for(int i=y;i<=m;i+=lowbit(i))
		{
			tree[x][i]+=k;
		}
		x+=lowbit(x);
	}
}
LL ask(int x,int y)
{
	LL res=0;
	while(x)
	{
		for(int i=y;i;i-=lowbit(i))
		{
			res+=tree[x][i];
		}
		x-=lowbit(x);
	}
	return res;
}
LL query(int x,int y,int X,int Y)
{
	return ask(X,Y)+ask(x-1,y-1)-ask(X,y-1)-ask(x-1,Y);
}
void solve(int l,int r,int L,int R)
{
	if(L>R)return;
	if(l==r)
	{
		for(int i=L;i<=R;i++)
		{
			if(!q[i].op)ans[q[i].id]=l;
		}
		return;
	}
	int mid=l+r>>1,cnt1=0,cnt2=0;
	for(int i=L;i<=R;i++)
	{
		if(q[i].op)
		{
			if(q[i].id<=mid)
			{
				q1[++cnt1]=q[i];
				add(q[i].x,q[i].y,-q[i].val);
			}
			else q2[++cnt2]=q[i];
		}
		else
		{
			LL x=query(q[i].x,q[i].y,q[i].X,q[i].Y);
			if(q[i].val>x)q1[++cnt1]=q[i];
			else q2[++cnt2]=q[i];
		}
	}
	for(int i=1;i<=cnt1;i++)
	{
		q[L+i-1]=q1[i];
	}
	for(int i=1;i<=cnt2;i++)
	{
		q[L+cnt1+i-1]=q2[i];
	}
	solve(mid+1,r,L+cnt1,R);
	for(int i=L;i<=L+cnt1-1;i++)
	{
		if(q[i].op)add(q[i].x,q[i].y,q[i].val);
	}
	solve(l,mid,L,L+cnt1-1);
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			LL sum;
			cin>>sum;
			add(i,j,sum);
		}
	}
	cin>>Q;
	for(int i=1;i<=Q;i++)
	{
		cin>>b[i].x>>b[i].y>>b[i].X>>b[i].Y>>b[i].val;
		b[i].op=0;
		b[i].id=i;
	}
	cin>>T;
	for(int i=1,p;i<=T;i++)
	{
		cin>>p;
		while(p--)
		{
			tot++;
			q[tot].op=1;
			q[tot].id=i;
			cin>>q[tot].x>>q[tot].y>>q[tot].val;
		}
	}
	for(int i=1;i<=Q;i++)
	{
		q[++tot]=b[i];
	}
	solve(1,T+1,1,tot);
	for(int i=1;i<=Q;i++)
	{
		cout<<(ans[i]>T?-1:ans[i]-1)<<" ";
	}
	return 0;
}
```
