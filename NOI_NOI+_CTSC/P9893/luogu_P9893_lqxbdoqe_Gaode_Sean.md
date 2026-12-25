似乎是一道挺套路的题？

先充分挖掘题目的性质，不难发现：最小团队力量值值只有 $\mathcal{O}(n)$ 种取值。

于是我们可以考虑枚举最小团队力量值，并用 dp 求出最小的最大团队力量值。

很容易设计出一个 dp：$f_i$ 表示考虑到第 $i$ 个士兵，此时最大团队力量值的最小值。

有转移：$\max(f_{i-2}$，$a_{i-1}+a_i) \to f_i$（$mn \leq a_{i-1}+a_i$），$\max(f_{i-1}$，$a_i) \to f_i$（$mn \leq a_i$）。

可以使用矩阵乘法进行转移，并用线段树维护转移矩阵。

为了每次只需要在线段树上修改一个矩阵，我们可以将最小团队力量值从小到大排序。

放一份代码，以免有人说我口胡。

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+5;
int T,n;
ll ans;
ll a[N];
struct node
{
	ll val; int pos,id;
}b[N*2];
struct matrix
{
	ll g[2][2];
	matrix()
	{
		for(int i=0;i<2;i++)
		{
			for(int j=0;j<2;j++) g[i][j]=1e18;
		}
	}
	matrix operator*(matrix b)
	{
		matrix c;
		for(int i=0;i<2;i++)
		{
			for(int j=0;j<2;j++)
			{
				for(int k=0;k<2;k++) c.g[i][j]=min(c.g[i][j],max(g[i][k],b.g[k][j]));
			}
		}
		return c;
	}
}t[N<<2],mt,res;
bool cmp(node a,node b){return a.val<b.val;}
void pushup(int p){t[p]=t[p<<1]*t[p<<1|1];}
void build(int p,int l,int r)
{
	if(l==r)
	{
		t[p].g[0][0]=a[l],t[p].g[0][1]=-1e18,t[p].g[1][1]=1e18;
		if(l==1) t[p].g[1][0]=1e18;
		else t[p].g[1][0]=a[l]+a[l-1];
		return;
	}
	int mid=(l+r)>>1; build(p<<1,l,mid),build(p<<1|1,mid+1,r),pushup(p);
}
void update(int p,int l,int r,int pos,int id)
{
	if(l==r) return (void)(t[p].g[id][0]=1e18);
	int mid=(l+r)>>1;
	if(pos<=mid) update(p<<1,l,mid,pos,id);
	else update(p<<1|1,mid+1,r,pos,id);
	pushup(p);
}
int main()
{
	scanf("%d",&T),mt.g[0][0]=-1e18;
	while(T--)
	{
		scanf("%d",&n);
		for(int i=1;i<=n;i++) scanf("%lld",&a[i]),b[i].val=a[i],b[i].pos=i,b[i].id=0;
		for(int i=1;i<n;i++) b[n+i].val=a[i]+a[i+1],b[n+i].pos=i+1,b[n+i].id=1;
		build(1,1,n),sort(b+1,b+2*n,cmp),ans=1e18;
		for(int i=1;i<2*n;i++)
		{
			res=mt*t[1],ans=min(ans,max(0ll,res.g[0][0]-b[i].val));
			update(1,1,n,b[i].pos,b[i].id);
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```
