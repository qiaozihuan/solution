题意应该是“最长对称区间”的意思吧。由这个并不难想到 manacher，但是对于题目中给的式子是很难进行 manacher 的，手玩两组数据发现对于一个差分数组 $D$，如果其中一个区间是**回文区间**，那么这个区间对应的原序列的区间一定是合法的。证明大佬们显然会，我就不多嘴了。

进一步的，题目中给出的查询价值是 $x_j-x_i$，稍微变化一下就是 $\sum_{k=i}^{j-1} D_k$。

而题目中又给到了一个特别有用的信息。

> $\forall i\in [1,n),x_i<x_{i+1}$

就是这个序列是一个**严格递增**的，这说明什么，差分数组都是正数啊。而题目中要求的又是对于一个区间内求出来他的最大的一个$\sum_{k=i}^{j-1} D_k$。这说明对于每一个回文区间，我们只需要求出他在这个 $[l,r]$ 的区间限制下的往左往右最大的扩展长度不就完了。

于是暴力算法现在有了想着怎么优化。

这里可以将区间分为三类：

1. 整个的回文区间都被 $[l,r]$ 所包裹。

2. 原本的区间从左边溢出了，这时现在的区间会以 $l$ 为左端点。

3. 原本的区间从右边溢出了，这时现在的区间会以 $r$ 为右端点。

感受一下 2，3 其实本质上是一样的，只不过把序列反转一下就可以了。

这里我们只对 1，2 做讨论。

首先看这个 1 情况，设他的区间为 $[a,b]$，他既然是整个回文区间全被 $[l,r]$ 所包裹住了那一定是

$$
l\le a\le b\le r
$$

这不就是一个类似于二维偏序的东西吗，我们离线所有的 $[l,r]$ 然后预处理出所有 $[a,b]$，全部大到小排序，对于当前这个 $l$，将所有的 $a\ge l$ 的区间值在 $b$ 下标处加入树状数组，接着查询就查一下所有的 $\le r$ 的权值的最大值就好了。

接着去看 2。

这里对于区间奇偶分类讨论。

对于奇数，我们设当前这个点的半径为 $c$。

那么因为他肯定溢出去了所以就有 $i-c+1\le l$。

而这个时候他的左端点一定是 $l$ 的，而右端点 $2\times i-l$ 要求 $\le r$。

所以 $i\le \left \lfloor \frac{l+r}{2} \right\rfloor$。

还是一个类似于二维偏序的东西，都小到大排序接着还是插入树状数组就完了。

对于偶数，我们设当前这个以 $i,i+1$ 中间为中心的区间的半径为 $d$。

那么因为他肯定溢出去了所以就有 $i-c+1\le l$。

右端点 $2\times i-l +1$ 要求 $\le r$。

所以 $i\le \left \lfloor \frac{l+r-1}{2} \right\rfloor$。（具体自己推一下就好了）

奇偶分类树状数组就可以做了。

细节很多，这里放一下代码吧。

```cpp
#include<bits/stdc++.h>
#define lowbit (x&(-x))
using namespace std;
int n,q,m;
int a[200005],d[200005],fd[200005];
int ms[400005],r[400005];
int ro[200005],re[200005],revro[200005],revre[200005];
struct Query{
	int l,r,uo,ue,id; 
}zq[200005],fq[200005];
int zs[200005],fs[200005];

struct Seg{
	int a,b;
}sg[400005];

bool cmpS(Seg x,Seg y)
{
	return x.a>y.a;
}

int ans[200005];

struct node{
	int now,id;
}od[200005],ev[200005];

bool cmp1(Query x,Query y)
{
	return x.l<y.l;
}

bool cmp2(Query x,Query y)
{
	return x.l>y.l;
 } 

int treeo[200005],treee[200005],tree[200005];
void updatee(int x,int v)
{
	while(x<=m)
		treee[x]=max(treee[x],v),x+=lowbit;
}
int querye(int x)
{
	int mx=0;
	while(x)
	{
		mx=max(mx,treee[x]);
		x-=lowbit;
	}
	return mx;
}

void updateo(int x,int v)
{
	while(x<=m)
		treeo[x]=max(treeo[x],v),x+=lowbit;
}
int queryo(int x)
{
	int mx=0;
	while(x)
	{
		mx=max(mx,treeo[x]);
		x-=lowbit;
	}
	return mx;
}

void update(int x,int v)
{
	while(x<=m)
		tree[x]=max(tree[x],v),x+=lowbit;
}
int query(int x)
{
	int mx=0;
	while(x)
	{
		mx=max(mx,tree[x]);
		x-=lowbit;
	}
	return mx;
}

bool cmpn(node x,node y)
{
	return x.now<y.now;
}

void solveleft()
{
	for(int i=1;i<=m;i++)
	{
		od[i]={i-ro[i]+1,i};
		ev[i]={i-re[i]+1,i};
	}
	
	sort(od+1,od+1+m,cmpn);
	sort(ev+1,ev+1+m,cmpn);
	
	int no=1,ne=1;
	
	for(int i=1;i<=q;i++)
	{
		while(no<=m&&od[no].now<=zq[i].l)
		{
			updateo(od[no].id,od[no].id);
			no++;
		}
		while(ne<=m&&ev[ne].now<=zq[i].l)
		{
			updatee(ev[ne].id,ev[ne].id);
			ne++;
		}
		int c=queryo(zq[i].uo);
		int l=zq[i].l;
		if(c>=l)
		{
			ans[zq[i].id]=max(ans[zq[i].id],zs[2*c-l]-zs[l-1]);
			c=querye(zq[i].ue);
			ans[zq[i].id]=max(ans[zq[i].id],zs[2*c-l+1]-zs[l-1]); 
		}
	}
}

void solveright()
{
	memset(treee,0,sizeof(treee));
	memset(treeo,0,sizeof(treeo));
	
	for(int i=1;i<=m;i++)
	{
		od[i]={i-revro[i]+1,i};
		ev[i]={i-revre[i]+1,i};
	}
	
	sort(od+1,od+1+m,cmpn);
	sort(ev+1,ev+1+m,cmpn);
	
	int no=1,ne=1;
	
	for(int i=1;i<=q;i++)
	{
		while(no<=m&&od[no].now<=fq[i].l)
		{
			updateo(od[no].id,od[no].id);
			no++;
		}
		while(ne<=m&&ev[ne].now<=fq[i].l)
		{
			updatee(ev[ne].id,ev[ne].id);
			ne++;
		}
		int l=fq[i].l;
		int c=queryo(fq[i].uo);
		if(c>=l)
		{
			ans[fq[i].id]=max(ans[fq[i].id],fs[2*c-l]-fs[l-1]);
			c=querye(fq[i].ue);
			ans[fq[i].id]=max(ans[fq[i].id],fs[2*c-l+1]-fs[l-1]); 
		}
	}
	
}

int main()
{
	freopen("symmetry.in","r",stdin);
	freopen("symmetry.out","w",stdout);
	scanf("%d",&n);
	m=n-1;
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&a[i]);
		d[i-1]=a[i]-a[i-1];
	}
	for(int i=1;i<=m;i++)
		fd[i]=d[m-i+1];
	for(int i=1;i<=m;i++)
	{
		zs[i]=zs[i-1]+d[i];
		fs[i]=fs[i-1]+fd[i];
	}
	int top=0;
	ms[0]=-1;
	ms[++top]=0;
	for(int i=1;i<n;i++)
	{
		ms[++top]=d[i];
		ms[++top]=0;
	}
	ms[++top]=-2;
	int id=0,mx=0;
	for(int i=1;i<=top;i++)
	{
		if(i<=mx)
			r[i]=min(mx-i+1,r[2*id-i]);
		else
			r[i]=1;
		while(ms[i-r[i]]==ms[i+r[i]])	
			r[i]++;
		if(i+r[i]-1>mx)
		{
			mx=i+r[i]-1;
			id=i;
		}
		if(i&1)
			re[((i-1)>>1)]=r[i]>>1;
		else
			ro[i>>1]=r[i]>>1;
	}
	for(int i=1;i<=m;i++)
	{
		revre[m-i]=re[i];
		revro[m-i+1]=ro[i];
	}
	scanf("%d",&q);
	for(int i=1;i<=q;i++)
	{
		int l,r;
		scanf("%d%d",&l,&r);
		r--;
		zq[i]={l,r,(l+r)>>1,(l+r-1)>>1,i};
		int nl=m+1-r,nr=m+1-l;
		fq[i]={nl,nr,(nl+nr)>>1,(nl+nr-1)>>1,i};
	}
	sort(zq+1,zq+1+q,cmp1);
	sort(fq+1,fq+1+q,cmp1);
	/*
	
	|
	|
	| 
	V
	
	*/
	solveleft();//<------
//	for(int i=1;i<=q;i++)
//		cout<<ans[i]<<"\n"; 
	solveright();
	
	int tp=0;
	for(int i=1;i<=m;i++)
	{
		if(re[i]>0)
			sg[++tp]={i-re[i]+1,i+re[i]};
		sg[++tp]={i-ro[i]+1,i+ro[i]-1};
	}
	
	sort(sg+1,sg+1+tp,cmpS);
	
	sort(zq+1,zq+1+q,cmp2);
	
//	for(int i=1;i<=q;i++)
//		cout<<ans[i]<<"\n";
	 
	
	int now=1;
	for(int i=1;i<=q;i++)
	{
		while(now<=tp&&sg[now].a>=zq[i].l)
			update(sg[now].b,zs[sg[now].b]-zs[sg[now].a-1]),now++;
		ans[zq[i].id]=max(ans[zq[i].id],query(zq[i].r));
	}
	
	for(int i=1;i<=q;i++)
		cout<<ans[i]<<"\n";
	return 0;
}
```
