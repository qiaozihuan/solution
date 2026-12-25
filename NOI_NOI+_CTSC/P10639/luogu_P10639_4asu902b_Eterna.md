势能分析线段树是显然的。

但是怎么实现有难度。

对 $2,3$ 操作：

如果递归到的当前区间，操作无效就直接返回。如果完全有效就打一个覆盖标记。

其他操作在随便维护一下。

就有：


```cpp
#include<bits/stdc++.h>
#define N 500005
#define int long long
#define rd read() 
#define gc getchar()
using namespace std;
int a[N];
int m,n;
inline int read()
{
	int x=0,ss=1,s=gc;
	while(!isdigit(s)&&s!='-')s=gc;
	if(s=='-')ss*=-1,s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+s-'0',s=gc;
	return ss*x;
}
struct linetree
{
	int lazy[N<<2]={0},sumv[N<<2]={0},maxx[N<<2]={0},minn[N<<2]={0},cover[N<<2]={0};
	bool ico[N<<2]={0};
	void pushup(int id)
	{
		sumv[id]=sumv[id<<1]+sumv[id<<1|1];
		maxx[id]=max(maxx[id<<1],maxx[id<<1|1]);
		minn[id]=min(minn[id<<1],minn[id<<1|1]);
	}
	void init(int id,int l,int r)
	{
		if(l==r)
		{
			maxx[id]=minn[id]=sumv[id]=a[l];
			return;
		}
		int mid=l+r>>1;
		init(id<<1,l,mid);
		init(id<<1|1,mid+1,r);
		pushup(id);
	}
	void pushdown(int id,int l,int r)
	{
		if(ico[id])
		{
			int mid=l+r>>1;
			minn[id<<1]=minn[id<<1|1]=maxx[id<<1]=maxx[id<<1|1]=cover[id<<1]=cover[id<<1|1]=cover[id];
			sumv[id<<1]=cover[id]*(mid-l+1);
			sumv[id<<1|1]=cover[id]*(r-mid);
			ico[id<<1]=ico[id<<1|1]=1;
		}
		if(lazy[id])
		{
			int mid=l+r>>1;
			lazy[id<<1]+=lazy[id];
			lazy[id<<1|1]+=lazy[id];
			sumv[id<<1]+=lazy[id]*(mid-l+1);
			sumv[id<<1|1]+=lazy[id]*(r-mid);
			minn[id<<1]+=lazy[id],minn[id<<1|1]+=lazy[id];
			maxx[id<<1]+=lazy[id],maxx[id<<1|1]+=lazy[id];
		}
		cover[id]=lazy[id]=ico[id]=0;
	}
	void ad(int id,int l,int r,int x,int y,int v)
	{
		if(l>=x&&r<=y&&minn[id]>=v)return;
		if(l>=x&&r<=y&&maxx[id]<v)
		{
			maxx[id]=minn[id]=cover[id]=v;
			sumv[id]=v*(r-l+1);
			ico[id]=1;
			return;
		}
		pushdown(id,l,r);
		int mid=l+r>>1;
		if(x<=mid)ad(id<<1,l,mid,x,y,v);
		if(y>mid)ad(id<<1|1,mid+1,r,x,y,v);
		pushup(id);
	}
	void add(int id,int l,int r,int x,int y,int v)
	{
		if(l>=x&&r<=y&&maxx[id]<=v)return;
		if(l>=x&&r<=y&&minn[id]>v)
		{
			maxx[id]=minn[id]=cover[id]=v;
			sumv[id]=v*(r-l+1);
			ico[id]=1;
			return;
		}
		pushdown(id,l,r);
		int mid=l+r>>1;
		if(x<=mid)add(id<<1,l,mid,x,y,v);
		if(y>mid)add(id<<1|1,mid+1,r,x,y,v);
		pushup(id);
	}
	void insert(int id,int l,int r,int x,int y,int v)
	{
		if(l>=x&&r<=y)
		{
			lazy[id]+=v;
			sumv[id]+=(r-l+1)*v;
			maxx[id]+=v,minn[id]+=v;
			return;
		}
		pushdown(id,l,r);
		int mid=l+r>>1;
		if(x<=mid)insert(id<<1,l,mid,x,y,v);
		if(y>mid)insert(id<<1|1,mid+1,r,x,y,v);
		pushup(id);
	}
	int ask(int id,int l,int r,int x,int y)
	{
		if(l>=x&&r<=y)return sumv[id];
		pushdown(id,l,r);
		int mid=l+r>>1,ans=0;
		if(x<=mid)ans+=ask(id<<1,l,mid,x,y);
		if(y>mid)ans+=ask(id<<1|1,mid+1,r,x,y);
		return ans;
	}
	int ask1(int id,int l,int r,int x,int y)
	{
		if(l>=x&&r<=y)return maxx[id];
		pushdown(id,l,r);
		int mid=l+r>>1,ans=INT_MIN;
		if(x<=mid)ans=max(ask1(id<<1,l,mid,x,y),ans);
		if(y>mid)ans=max(ask1(id<<1|1,mid+1,r,x,y),ans);
		return ans;
	}
	int ask2(int id,int l,int r,int x,int y)
	{
		if(l>=x&&r<=y)return minn[id];
		pushdown(id,l,r);
		int mid=l+r>>1,ans=INT_MAX;
		if(x<=mid)ans=min(ask2(id<<1,l,mid,x,y),ans);
		if(y>mid)ans=min(ask2(id<<1|1,mid+1,r,x,y),ans);
		return ans;
	}
}tree;
signed main()
{
	n=rd;
	for(int i=1;i<=n;i++)a[i]=rd;
	m=rd;
	tree.init(1,1,n); 
	while(m--)
	{
		int x=rd,l=rd,r=rd;
		if(x==1)
		{
			int k=rd;
			tree.insert(1,1,n,l,r,k);
		}
		if(x==2)
		{
			int k=rd;
			tree.ad(1,1,n,l,r,k);
		}
		if(x==3)
		{
			int k=rd;
			tree.add(1,1,n,l,r,k);
		}
		if(x==4)
		{
			cout<<tree.ask(1,1,n,l,r)<<'\n';
		}
		if(x==5)
		{
			cout<<tree.ask1(1,1,n,l,r)<<'\n';
		}
		if(x==6)
		{
			cout<<tree.ask2(1,1,n,l,r)<<'\n';
		}
	}
	return 0;
}
```

跑得飞快，但是 wa 了一部分。

其实以上的势能是有问题的，考虑的并不周全。

以上是我踩的坑。

###  正确的做法

线段树维护区间和，区间最大值，区间最小值，严格区间次大值，严格区间次小值，区间最大值个数，区间最小值个数，~~常数竟然不炸~~。

标记：区间加标记，最小值增量，最大值增量。

操作 $3$：

当 $x$ 大于最大值，直接退出。

当 $x$ 在最大值和次大值之间，打标记，然后直接退出。

否则继续递归。

操作 $2$ 同理。

`pushup` 和 `pushdown` 非常长。

####  pushup

区间最大值，区间最小值，区间和的维护没有区别。

其他的分类讨论一下。看代码很好理解。


```cpp
void pushup(int id)
	{
		int l=id<<1,r=id<<1|1;
		sumv[id]=sumv[l]+sumv[r];//区间和
		if(maxx[l]==maxx[r])//最大值，次大值，最大值计数
		{
			maxx[id]=maxx[l];
			maxcnt[id]=maxcnt[l]+maxcnt[r];
			cd[id]=max(cd[l],cd[r]);
		}
		else if(maxx[l]>maxx[r])
		{
			maxx[id]=maxx[l];
			maxcnt[id]=maxcnt[l];
			cd[id]=max(cd[l],maxx[r]);
		}
		else
		{
			maxx[id]=maxx[r];
			maxcnt[id]=maxcnt[r];
			cd[id]=max(maxx[l],cd[r]);
		}
		if(minn[l]==minn[r])//同理
		{
			minn[id]=minn[l];
			mincnt[id]=mincnt[l]+mincnt[r];
			cx[id]=min(cx[l],cx[r]);
		}
		else if(minn[l]<minn[r])
		{
			minn[id]=minn[l];
			mincnt[id]=mincnt[l];
			cx[id]=min(cx[l],minn[r]);
		}
		else
		{
			minn[id]=minn[r];
			mincnt[id]=mincnt[r];
			cx[id]=min(minn[l],cx[r]);
		}
	}
```
####  pushdown

只需要注意操作 $1$ 的优先级是最高的，所以最先下传。很多人 70 分就是因为这个没有特判区间里只有两个不同的数的情况（次大值等于最小值，最大值等于次小值）。

代码封装一下更短。


```cpp
void pushadd(int id,int l,int r,int x)//操作1下传 
	{
		lazy[id]+=x;minn[id]+=x,maxx[id]+=x;
		sumv[id]+=x*(r-l+1);
		if(cd[id]!=-INT_MAX)cd[id]+=x;
		if(cx[id]!=INT_MAX)cx[id]+=x;
		if(tag1[id]!=-INT_MAX)tag1[id]+=x;
		if(tag2[id]!=INT_MAX)tag2[id]+=x;
	}
	void pushmax(int id,int x)//操作2下传
	{
		if(minn[id]>=x)return;
		sumv[id]+=(x-minn[id])*mincnt[id];
		if(minn[id]==maxx[id])maxx[id]=x;
		if(minn[id]==cd[id])cd[id]=x;
		if(tag2[id]<x)tag2[id]=x;
		minn[id]=x,tag1[id]=x;
	}
	void pushmin(int id,int x)//操作3下传
	{
		if(maxx[id]<=x)return;
		sumv[id]+=(x-maxx[id])*maxcnt[id];
		if(maxx[id]==minn[id])minn[id]=x;
		if(maxx[id]==cx[id])cx[id]=x;
		if(tag1[id]>x)tag1[id]=x;
		maxx[id]=x,tag2[id]=x;
	}
	void pushdown(int id,int l,int r)
	{
		if(lazy[id])
		{
			int mid=l+r>>1;
			pushadd(id<<1,l,mid,lazy[id]);
			pushadd(id<<1|1,mid+1,r,lazy[id]);
			lazy[id]=0;
		}
		if(tag1[id]!=-INT_MAX)
		{
			pushmax(id<<1,tag1[id]);
			pushmax(id<<1|1,tag1[id]);
			tag1[id]=-INT_MAX;
		}
		if(tag2[id]!=INT_MAX)
		{
			pushmin(id<<1,tag2[id]);
			pushmin(id<<1|1,tag2[id]);
			tag2[id]=INT_MAX;
		} 
	}
```

其他的比较好写，操作 $2,3$ 注意一下势能的判断。

操作 $2$：


```cpp
if(minn[id]>=v)return;
if(l>=x&&r<=y&&cx[id]>v)
{
  pushmax(id,v);
  return;
}
```

操作 $3$：


```cpp
if(maxx[id]<=v)return;
if(l>=x&&r<=y&&cd[id]<v)
{
  pushmin(id,v);
  return;
}
```
最后给一个完整代码。


```cpp
#include<bits/stdc++.h>
#define N 500005
#define int long long
#define rd read() 
#define gc getchar()
using namespace std;
int a[N];
int m,n;
inline int read()
{
	int x=0,ss=1,s=gc;
	while(!isdigit(s)&&s!='-')s=gc;
	if(s=='-')ss*=-1,s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+s-'0',s=gc;
	return ss*x;
}
struct linetree
{
	int lazy[N<<2]={0},sumv[N<<2],maxx[N<<2],minn[N<<2],cd[N<<2],cx[N<<2],maxcnt[N<<2],mincnt[N<<2];
	int tag1[N<<2],tag2[N<<2];
	void pushup(int id)
	{
		int l=id<<1,r=id<<1|1;
		sumv[id]=sumv[l]+sumv[r];
		if(maxx[l]==maxx[r])
		{
			maxx[id]=maxx[l];
			maxcnt[id]=maxcnt[l]+maxcnt[r];
			cd[id]=max(cd[l],cd[r]);
		}
		else if(maxx[l]>maxx[r])
		{
			maxx[id]=maxx[l];
			maxcnt[id]=maxcnt[l];
			cd[id]=max(cd[l],maxx[r]);
		}
		else
		{
			maxx[id]=maxx[r];
			maxcnt[id]=maxcnt[r];
			cd[id]=max(maxx[l],cd[r]);
		}
		if(minn[l]==minn[r])
		{
			minn[id]=minn[l];
			mincnt[id]=mincnt[l]+mincnt[r];
			cx[id]=min(cx[l],cx[r]);
		}
		else if(minn[l]<minn[r])
		{
			minn[id]=minn[l];
			mincnt[id]=mincnt[l];
			cx[id]=min(cx[l],minn[r]);
		}
		else
		{
			minn[id]=minn[r];
			mincnt[id]=mincnt[r];
			cx[id]=min(minn[l],cx[r]);
		}
	}
	void init(int id,int l,int r)
	{
		tag1[id]=-INT_MAX,tag2[id]=INT_MAX;
		if(l==r)
		{
			maxx[id]=minn[id]=sumv[id]=a[l];
			cd[id]=-INT_MAX,cx[id]=INT_MAX;
			maxcnt[id]=mincnt[id]=1;
			return;
		}
		int mid=l+r>>1;
		init(id<<1,l,mid);
		init(id<<1|1,mid+1,r);
		pushup(id);
	}
	void pushadd(int id,int l,int r,int x)
	{
		lazy[id]+=x;minn[id]+=x,maxx[id]+=x;
		sumv[id]+=x*(r-l+1);
		if(cd[id]!=-INT_MAX)cd[id]+=x;
		if(cx[id]!=INT_MAX)cx[id]+=x;
		if(tag1[id]!=-INT_MAX)tag1[id]+=x;
		if(tag2[id]!=INT_MAX)tag2[id]+=x;
	}
	void pushmax(int id,int x)
	{
		if(minn[id]>=x)return;
		sumv[id]+=(x-minn[id])*mincnt[id];
		if(minn[id]==maxx[id])maxx[id]=x;
		if(minn[id]==cd[id])cd[id]=x;
		if(tag2[id]<x)tag2[id]=x;
		minn[id]=x,tag1[id]=x;
	}
	void pushmin(int id,int x)
	{
		if(maxx[id]<=x)return;
		sumv[id]+=(x-maxx[id])*maxcnt[id];
		if(maxx[id]==minn[id])minn[id]=x;
		if(maxx[id]==cx[id])cx[id]=x;
		if(tag1[id]>x)tag1[id]=x;
		maxx[id]=x,tag2[id]=x;
	}
	void pushdown(int id,int l,int r)
	{
		if(lazy[id])
		{
			int mid=l+r>>1;
			pushadd(id<<1,l,mid,lazy[id]);
			pushadd(id<<1|1,mid+1,r,lazy[id]);
			lazy[id]=0;
		}
		if(tag1[id]!=-INT_MAX)
		{
			pushmax(id<<1,tag1[id]);
			pushmax(id<<1|1,tag1[id]);
			tag1[id]=-INT_MAX;
		}
		if(tag2[id]!=INT_MAX)
		{
			pushmin(id<<1,tag2[id]);
			pushmin(id<<1|1,tag2[id]);
			tag2[id]=INT_MAX;
		} 
	}
	void ad(int id,int l,int r,int x,int y,int v)
	{
		if(minn[id]>=v)return;
		if(l>=x&&r<=y&&cx[id]>v)
		{
			pushmax(id,v);
			return;
		}
		pushdown(id,l,r);
		int mid=l+r>>1;
		if(x<=mid)ad(id<<1,l,mid,x,y,v);
		if(y>mid)ad(id<<1|1,mid+1,r,x,y,v);
		pushup(id);
	}
	void add(int id,int l,int r,int x,int y,int v)
	{
		if(maxx[id]<=v)return;
		if(l>=x&&r<=y&&cd[id]<v)
		{
			pushmin(id,v);
			return;
		}
		pushdown(id,l,r);
		int mid=l+r>>1;
		if(x<=mid)add(id<<1,l,mid,x,y,v);
		if(y>mid)add(id<<1|1,mid+1,r,x,y,v);
		pushup(id);
	}
	void insert(int id,int l,int r,int x,int y,int v)
	{
		if(l>=x&&r<=y)
		{
			pushadd(id,l,r,v);
			return;
		}
		pushdown(id,l,r);
		int mid=l+r>>1;
		if(x<=mid)insert(id<<1,l,mid,x,y,v);
		if(y>mid)insert(id<<1|1,mid+1,r,x,y,v);
		pushup(id);
	}
	int ask(int id,int l,int r,int x,int y)
	{
		if(l>=x&&r<=y)return sumv[id];
		pushdown(id,l,r);
		int mid=l+r>>1,ans=0;
		if(x<=mid)ans+=ask(id<<1,l,mid,x,y);
		if(y>mid)ans+=ask(id<<1|1,mid+1,r,x,y);
		return ans;
	}
	int ask1(int id,int l,int r,int x,int y)
	{
		if(l>=x&&r<=y)return maxx[id];
		pushdown(id,l,r);
		int mid=l+r>>1,ans=INT_MIN;
		if(x<=mid)ans=max(ask1(id<<1,l,mid,x,y),ans);
		if(y>mid)ans=max(ask1(id<<1|1,mid+1,r,x,y),ans);
		return ans;
	}
	int ask2(int id,int l,int r,int x,int y)
	{
		if(l>=x&&r<=y)return minn[id];
		pushdown(id,l,r);
		int mid=l+r>>1,ans=INT_MAX;
		if(x<=mid)ans=min(ask2(id<<1,l,mid,x,y),ans);
		if(y>mid)ans=min(ask2(id<<1|1,mid+1,r,x,y),ans);
		return ans;
	}
}tree;
signed main()
{
	n=rd;
	for(int i=1;i<=n;i++)a[i]=rd;
	m=rd;
	tree.init(1,1,n); 
	while(m--)
	{
		int x=rd,l=rd,r=rd;
		if(x==1)
		{
			int k=rd;
			tree.insert(1,1,n,l,r,k);
		}
		if(x==2)
		{
			int k=rd;
			tree.ad(1,1,n,l,r,k);
		}
		if(x==3)
		{
			int k=rd;
			tree.add(1,1,n,l,r,k);
		}
		if(x==4)cout<<tree.ask(1,1,n,l,r)<<'\n';
		if(x==5)cout<<tree.ask1(1,1,n,l,r)<<'\n';
		if(x==6)cout<<tree.ask2(1,1,n,l,r)<<'\n';
	}
	return 0;
}
```

其实一个维护区间的题出现了一些奇怪的操作时，就该想到势能线段树（有势能）和分块（无势能）。
