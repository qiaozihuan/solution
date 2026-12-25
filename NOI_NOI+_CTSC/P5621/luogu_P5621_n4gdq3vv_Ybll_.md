四维偏序，这里用的 CDQ 套树套树。

看一眼三维偏序，排序解决一维，树套树解决两维，

再来看这题，多出一维，用树套树套树？空间好像不够，而且有**大常数**，那我们就可以使用 CDQ 解决多出来的一维。

接着思考 dp，我们称对于点 $i$，四维属性均小于等于 $i$ 的点所组成的点集为 $\mathbb A$，令 $dp_i$ 表示以第 $i$ 个点为路径上最后一个点的最大值，那我们就有：

$$$dp_i=sum_i+\max_{j\in\mathbb{A}}dp_j$$$

这里使用的是 CDQ 套二维线段树。
 
# 代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
int read()
{
	int f=1,x=0;
	char c;
	while(!isdigit(c=getchar()))
	{
		if(c=='-')f=-1;
	}
	while(isdigit(c))
	{
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
void write(LL x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9)write(x/10);
	putchar(x%10+48);
}
const int N=5e4+1,M=1e5+1;
struct Segment_Tree
{
	int ls,rs;
	LL sum;
}tree[M<<8];
struct node
{
	int k,x,y,z,id,val;
}a[N];
int cnt,root[M<<2],n,m1,m2,A[N];
LL ans=-LONG_LONG_MAX,dp[N];
void push_up(int id)
{
	tree[id].sum=max(tree[tree[id].ls].sum,tree[tree[id].rs].sum);
}
void sed_update(int id,int l,int r,int p,LL sum)
{
	if(l==r)
	{
		tree[id].sum=max(tree[id].sum,sum);
		return;
	}
	int mid=l+r>>1;
	if(p<=mid)
	{
		if(tree[id].ls==0)tree[id].ls=++cnt;
		sed_update(tree[id].ls,l,mid,p,sum);
	}
	else
	{
		if(tree[id].rs==0)tree[id].rs=++cnt;
		sed_update(tree[id].rs,mid+1,r,p,sum);
	}
	push_up(id);
}
void fst_update(int id,int l,int r,int p,int v,LL sum)
{
	if(r<p||l>p)return;
	if(root[id]==0)root[id]=++cnt;
	sed_update(root[id],1,m2,v,sum);
	if(l==r)return;
	int mid=l+r>>1;
	fst_update(id*2,l,mid,p,v,sum);
	fst_update(id*2+1,mid+1,r,p,v,sum);
}
LL sed_query(int id,int l,int r,int ql,int qr)
{
	if(l>qr||r<ql||id==0)return 0;
	if(l>=ql&&r<=qr)return tree[id].sum;
	int mid=l+r>>1;
	return max(sed_query(tree[id].ls,l,mid,ql,qr),sed_query(tree[id].rs,mid+1,r,ql,qr));
}
LL fst_query(int id,int l,int r,int fl,int fr,int sl,int sr)
{
	if(l>fr||r<fl)return 0;
	if(l>=fl&&r<=fr)return sed_query(root[id],1,m2,sl,sr);
	int mid=l+r>>1;
	return max(fst_query(id*2,l,mid,fl,fr,sl,sr),fst_query(id*2+1,mid+1,r,fl,fr,sl,sr));
}
bool cmp(node i,node j)
{
	return i.x!=j.x?i.x<j.x:i.y!=j.y?i.y<j.y:i.z<j.z;
}
void clear(int id,int l,int r,int p)
{
	if(r<p||l>p)return;
	root[id]=0;
	if(l==r)return;
	int mid=l+r>>1;
	clear(id*2,l,mid,p);
	clear(id*2+1,mid+1,r,p);
}
void cdq(int l,int r)
{
	if(l==r)return;
	stable_sort(a+l,a+1+r,[](node i,node j){return i.k!=j.k?i.k<j.k:i.x!=j.x?i.x<j.x:i.y!=j.y?i.y<j.y:i.z<j.z;});
	int mid=l+r>>1;
	cdq(l,mid);
	stable_sort(a+l,a+1+mid,cmp);
	stable_sort(a+mid+1,a+r+1,cmp);
	for(int i=l,j=mid+1;j<=r;j++)
	{
		for(;i<=mid&&a[i].x<=a[j].x;i++)
		{
			fst_update(1,1,m1,a[i].y,a[i].z,dp[a[i].id]);
		}
		dp[a[j].id]=max(dp[a[j].id],fst_query(1,1,m1,1,a[j].y,1,a[j].z)+a[j].val);
	}
	for(int i=l;i<=mid;i++)
	{
		clear(1,1,m1,a[i].y);
	}
	for(int i=1;i<=cnt;i++)
	{
        tree[i].ls=tree[i].rs=tree[i].sum=0;
    }
	cnt=0;
	cdq(mid+1,r);
}
signed main()
{
	n=read();
	for(int i=1,k,x,y,z,val;i<=n;i++)
	{
		k=read();
		x=read();
		y=read();
		z=read();
		val=read();
		a[i]={k,x,y,z,i,val};
		dp[i]=val;
		A[i]=y;
	}
	stable_sort(A+1,A+1+n);
	m1=unique(A+1,A+1+n)-A-1;
	for(int i=1;i<=n;i++)
	{
		a[i].y=lower_bound(A+1,A+1+m1,a[i].y)-A;
	}
	for(int i=1;i<=n;i++)
	{
		A[i]=a[i].z;
	}
	stable_sort(A+1,A+1+n);
	m2=unique(A+1,A+1+n)-A-1;
	for(int i=1;i<=n;i++)
	{
		a[i].z=lower_bound(A+1,A+1+m2,a[i].z)-A;
	}
	cdq(1,n);
	for(int i=1;i<=n;i++)
	{
		ans=max(ans,dp[i]);
	}
	write(ans);
	return 0;
}
```
