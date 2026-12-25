# 题意

给定一个序列，每个位置对应一个一次函数，每次操作可以把某一位置的一次函数修改成另一个，或者查询位置在 $[l,r]$ 中的一次函数与直线 $x=z$ 的交点中，纵坐标的最大值。 

# 解法

以下设 $k_i$ 表示第 $i$ 条一次函数的斜率，$b_i$ 表示第 $i$ 条一次函数的截距。

观察到时限很大，数据范围也比较小，考虑分块。

具体的，对于每一次修改，把它所在的块内的所有一次函数拿出来，建出一个类似下凸壳的东西。即为求出对于这个块里的每一个 $k_i,b_i$ ，它在这个块内在 $L_i\leq x\leq R_i$ 时是这个块内的最大值，如果无法成为最大值，那么 $L_i=R_i=-1$。

先讲怎么查询，再讲怎么求 $L_i,R_i$。

我们可以先把查询变成在一个个块里查询，现在转化成怎么在一个块内查询。

我们可以把 $L_i\neq -1$ 的点按照 $L_i$ 排序，那么对于排序后相邻的两个下标 $n,m=n+1$ 一定有 $L_m=R_n$。

那么可以把排序后的 $L_i,R_i$ 放到一个 `vector` 里面，假设这些 $L_i,R_i$ 放到 `vector` 里面叫 $Left_i,Right_i$ 以及还要加入它的下标 $num_i$，如果要查询直线 $x=z$，可以在 `vector` 中二分一个 $i$ 使得 $Left_i\leq x\leq Right_i$ 那么在这个块内，对于直线 $x=z$，取 $num_i$ 这条一次函数可以使得交点的纵坐标最大。

这样一次查询的时间复杂度为$O(\sqrt n \log(\sqrt n))$，瓶颈在于二分。

现在讲怎么求 $L_i,R_i$。

可以先按照 $b_i$ 为第一关键字从大到小，$k_i$ 为第二关键字从大到小排序，先把那些在这个块内永远不可能成为最大值的一次函数踢出去，即为如果有 $i\neq j$ 使得 $k_i\leq k_j ,b_i\leq b_j$ 那么第 $i$ 条一次函数就永远不可能成为最大值。

然后就像求下凸壳一样，用一个栈，如果当前直线与栈顶直线的交点的横坐标是小于栈中第二条直线与当前直线的交点，那么可以把栈顶直线踢掉。

如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/2acgnfpv.png)

当蓝色直线在加入的时候，红色直线为栈顶直线，黑色直线为栈中第二条直线。

一次修改时间复杂度 $O(\sqrt n\log(\sqrt n))$，瓶颈在于排序。

总时间复杂度 $O(m\sqrt n\log(\sqrt n))$。

块长取小一点，因为在一个块内有机会成为最大值的直线不多，所以二分跑不满。

```cpp
#include<bits/stdc++.h>
#define re register int
#define ll long long
using namespace std;
const int N=2e5+5,M=305;
struct node
{
	ll t,k,b;
	int num;
}a[N],b[N],c[N];
int n,m,nown,nowm;
int belong[N],L[N],R[N],tot,sqrtn;
int sta[M];
vector<double>g[N];
vector<int>itnum[N];
inline int read(){int x=0,f=1;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-'){f=-1;}ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return x*f;}
void pre()
{
	for(int i=1;i<=n;i++)
	{
		int nowl=i,nowr=i+sqrtn;
		nowr=min(nowr,n);
		i=nowr;
		tot++;
		L[tot]=nowl,R[tot]=nowr;
		for(int j=nowl;j<=nowr;j++)belong[j]=tot;
	}
	for(int i=1;i<=n;i++)a[i].num=i;
}
double jiao(node x,node y){return (x.b-y.b+0.0)/(y.k-x.k+0.0);}
bool cmp(node x,node y)
{
	if(x.b==y.b)return x.k>y.k;
	return x.b>y.b;
}
ll query(int x,ll y)
{
	re l=0,r=g[x].size()-1,nowans=0;
	ll ans=-1e18;
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if(y>g[x][mid])
		{
			nowans=mid;
			l=mid+1;
		}
		else r=mid-1;
	}
	r=g[x].size()-1;
	int nowl=nowans-2;
	int nowr=nowans+2;
	if(nowl<0)nowl=0;
	if(nowr>r)nowr=r;
	for(int i=nowl;i<=nowr;i++)ans=max(ans,y*a[itnum[x][i]].k+a[itnum[x][i]].b);
	return ans;
}
int main()
{
	n=read(),m=read();
	sqrtn=sqrt(n)+1;
	sqrtn*=0.5;
	if(sqrtn<1)sqrtn=1;
	pre();
	for(int i=1;i<=m;i++)
	{
		int opt,num;
		ll t,x,y;
		opt=read();
		if(opt==1)
		{
			t=read(),num=read(),x=read(),y=read();
			a[num].k=x;
			a[num].b=y-x*t;
			nown=nowm=0;
			int nowl=L[belong[num]],nowr=R[belong[num]];
			for(re j=nowl;j<=nowr;j++)if(a[j].k!=0||a[j].b!=0)b[++nown]=a[j];
			sort(b+1,b+1+nown,cmp);
			ll lasmax=-1e18;
			for(re j=1;j<=nown;j++)
			{
				if(lasmax>=b[j].k)continue;
				lasmax=b[j].k;
				c[++nowm]=b[j];
			}
			g[belong[num]].clear(),itnum[belong[num]].clear();
			if(nowm==1)
			{
				g[belong[num]].push_back(0),itnum[belong[num]].push_back(c[1].num);
				continue;
			}
			sta[0]=2;
			sta[1]=1,sta[2]=2;
			for(re j=3;j<=nowm;j++)
			{
				while(sta[0]>1&&jiao(c[sta[sta[0]-1]],c[j])<jiao(c[sta[sta[0]-1]],c[sta[sta[0]]]))sta[0]--;
				sta[++sta[0]]=j;
			}
			g[belong[num]].push_back(0),itnum[belong[num]].push_back(c[sta[1]].num);
			for(re j=2;j<=sta[0];j++)
			{
				g[belong[num]].push_back(jiao(c[sta[j-1]],c[sta[j]]));
				itnum[belong[num]].push_back(c[sta[j]].num);
			}
		}
		if(opt==2)
		{
			t=read(),x=read(),y=read();
			if(x>y)swap(x,y);
			ll nowans=-1e18;
			if(y-x+1<=3*sqrtn)
			{
				for(re j=x;j<=y;j++)
				{
					if(a[j].k==0&&a[j].b==0)continue;
					nowans=max(nowans,a[j].k*t+a[j].b);
				}
				if(nowans==-1e18)printf("nema\n");
				else printf("%lld\n",nowans);
				continue;
			}
			int nowl=R[belong[x]]+1,nowr=L[belong[y]]-1;
			if(nowl<=nowr)for(re j=belong[nowl];j<=belong[nowr];j++)nowans=max(nowans,query(j,t));
			for(re j=x;j<nowl;j++)
			{
				if(a[j].k==0&&a[j].b==0)continue;
				nowans=max(nowans,a[j].k*t+a[j].b);
			}
			for(re j=nowr+1;j<=y;j++)
			{
				if(a[j].k==0&&a[j].b==0)continue;
				nowans=max(nowans,a[j].k*t+a[j].b);
			}
			if(nowans==-1e18)printf("nema\n");
			else printf("%lld\n",nowans);
		}
	}
}
