wjq是笨蛋，他没想到可以将修改操作化归为交换操作，于是有了这个乱搞做法。

首先我们发现这题执行有关右端点的操作室容易的，而左端点移动可能会造成较大的改变，所以可以考虑使用回滚莫队规避掉左端点的移动。

对于一个询问，我们发现其答案可以表示为 $x+\sum a_ib_i$，其中 $a_i$ 是原数组，$b_i$ 是贡献数组，不难发现对于一段确定的操作序列，其 $x$ 和 $b$ 是相同的。

那怎么求 $x$ 和 $b$ 呢？因为它们和 $a$ 无关，所以我们定义一个数列 $c_i=p+i$，其中 $p\ge 10^9$，那么对 $c_i$ 执行操作，处理一个询问时：

1. 如果 $c_x<p$，那么说明这一位置上的数与原序列没有关系，$x\leftarrow x+c_x$
2. 如果 $c_x\ge p$，说明这一位置上本来应该填 $a_{c_x-p}$，所以 $b_{c_x-p}\leftarrow b_{c_x-p}+1$。

假设左端点所在块将某个询问分为了 $[l,mid]$ 和 $[mid+1,r]$ 两部分，可以对于 $[l,mid]$ 暴力维护 $a$ 数组，$[mid+1,r]$ 部分因为右端点递增所以 $b_i$ 也是容易维护的。

当然为了保证复杂度，需要使用回退数据结构维护 $a$ 数组。

接下来问题转化为如下三个操作：

1. $a_i\leftarrow x$
2. $b_i\leftarrow x$
3. 求 $\sum_{i=1}^n a_ib_i$。

操作次数为 $O(n\sqrt n)$（假定 $n,m,q$ 同阶），而这个问题可以做到 $O(1)$，所以总时间复杂度为 $O(n\sqrt n)$。

喜提最劣解。

```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
using namespace std;
#define uint unsigned int
const int N=200009,B=450,inf=1e9+10;
int n,m,Q;
int op[N],x[N],y[N];
struct Quer{
	int l,r,id;
}q[N];
int block[N];
bool cmp(Quer x,Quer y){return block[x.l]==block[y.l]?x.r<y.r:x.l<y.l;}
uint a[N],b[N],c[N];
uint staa[N<<1][2],topa=0;
uint stab[N<<1][2],topb=0;
uint stac[N<<1][2],topc=0;
uint sum,s0=0;
void change(int pos,uint x,uint *v,uint stav[N<<1][2],uint &topv)
{
//	cout<<pos<<" "<<x<<endl;
	topv++;
	stav[topv][0]=pos;
	stav[topv][1]=v[pos];
	sum-=a[pos]*b[pos];
	v[pos]=x;
	sum+=a[pos]*b[pos];
}
void revoke(int tim,uint *v,uint stav[N<<1][2],uint &topv)
{
	while(topv>tim)
	{
		int pos=stav[topv][0],val=stav[topv][1];
		sum-=a[pos]*b[pos];
		v[pos]=val;
		sum+=a[pos]*b[pos];
		topv--;
	}
}
void swap_(int p,int q,uint *v,uint stav[N<<1][2],uint &topv)
{
//	cout<<"swap"<<endl;
	uint x=v[p],y=v[q];
	change(p,y,v,stav,topv);
//	cout<<"change successful"<<endl;
	change(q,x,v,stav,topv);
}
uint ans[N];
signed main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) scanf("%u",&a[i]),c[i]=i+inf;
	for(int i=1;i<=m;i++)
	{
		scanf("%d%d",&op[i],&x[i]);
		if(op[i]!=3) scanf("%d",&y[i]);
	}
	scanf("%d",&Q);
	for(int i=1;i<=m;i++) block[i]=block[i-1]+(i%B==1);
	for(int i=1;i<=Q;i++) scanf("%d%d",&q[i].l,&q[i].r),q[i].id=i;
	sort(q+1,q+Q+1,cmp);
	int r=0;
	for(int i=1;i<=Q;i++)
	{
//		cout<<i<<endl;
		if(i==1||block[q[i].l]!=block[q[i-1].l])
		{
			revoke(0,a,staa,topa);
			revoke(0,b,stab,topb);
			revoke(0,c,stac,topc);
			sum=0;
			for(int j=1;j<=n;j++) c[j]=inf+j;
			r=block[q[i].l]*B+1;
		}
		if(block[q[i].l]==block[q[i].r])
		{
			uint res=0;
			for(int j=q[i].l;j<=q[i].r;j++)
			{
				if(op[j]==1) change(x[j],y[j],c,stac,topc);
				if(op[j]==2) swap_(x[j],y[j],c,stac,topc);
				if(op[j]==3)
				{
					if(c[x[j]]<=inf) res+=c[x[j]];
					else res+=a[c[x[j]]-inf];
				}
			}
			ans[q[i].id]=res;
			revoke(0,c,stac,topc);
		}
		else
		{
			for(;r<=q[i].r;r++)
			{
				if(op[r]==1) change(x[r],y[r],c,stac,topc);
				if(op[r]==2) swap_(x[r],y[r],c,stac,topc);
				if(op[r]==3)
				{
					if(c[x[r]]<=inf) sum+=c[x[r]];
					else
					{
						int pos=c[x[r]]-inf;
						change(pos,b[pos]+1,b,stab,topb);
					}
				}
			}
			uint res=0;
			for(int l=q[i].l;block[l]==block[q[i].l];l++)
			{
				if(op[l]==1) change(x[l],y[l],a,staa,topa);
				if(op[l]==2) swap_(x[l],y[l],a,staa,topa);
				if(op[l]==3) res+=a[x[l]];
			}
			ans[q[i].id]=res+sum;
			revoke(0,a,staa,topa);
		}
	}
	for(int i=1;i<=Q;i++) printf("%u\n",ans[i]);
}
```
