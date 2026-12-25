因为是求每个小朋友的最大愉悦值，一定是要跑背包的。

暴力的一种思路是正着跑一遍，再逆着跑一遍，然后将 $l$ 之前的结果和 $r$ 之后的结果合并。

但是这样的合并是 $O(m^2)$ 的。

还有一种暴力的方法是对每一组 $[l,r]$ 重新计算，这样每一问的时间就是 $O(nm)$ 的。

因为合并的时间复杂度太大，必须舍弃，第二种方法每一问重新计算，重复的运算很多。

所以可以预处理出不包含一些 $[l,r]$ 的背包，然后暴力添加剩余块，一定不能计算所有，可以分块。

记 $f_{i,j,k}$ 表示前 $i$ 块和后 $n-j+1$ 块的花费为 $k$ 的最大愉悦值。

转移时，暴力添加多余部分即可，块长可以取 $\sqrt n$，预处理时间复杂度 $O(nm\sqrt n)$，询问时间复杂度是 $O(qm\sqrt n)$。

多重背包部分，可以使用单调优化，二进制优化会多个 $\log$。

注意，题目中愉悦度之和是取模后的！

代码：

```cpp
#include<cstdio>
#include<algorithm>
#include<cmath>
#define ll long long
using namespace std;
const int mod=1e8+7;
int T,n,m,Q,c[1005],lim[1005],blen,t;
int st[40],ed[40],pos[1005],cnt,id[1005];
int head,tail;
ll f[35][35][1005],d[1005],dp[1005],v[1005];
struct node{
	int x;
	ll v;
}q[1005];
void add(int ax,int ay,int bx,int by,int l,int r)
{
//	printf("%d %d %d %d\n",ax,ay,bx,by);
	for(int i=0;i<=m;i++)
	{
		f[ax][ay][i]=f[bx][by][i];
	}
	for(int i=l;i<=r;i++)
	{
		for(int j=0;j<c[i];j++)
		{
			head=1,tail=cnt=0;
			for(int k=j;k<=m;k+=c[i])
			{
				d[++cnt]=f[ax][ay][k];
				id[cnt]=k;
			}
			for(int k=1;k<=cnt;k++)
			{
				while(head<=tail&&q[head].x<k-lim[i]) head++;
				while(head<=tail&&q[tail].v<=d[k]-k*v[i]) tail--;
				q[++tail]=(node){k,d[k]-k*v[i]};
				f[ax][ay][id[k]]=max(f[ax][ay][id[k]],q[head].v+k*v[i]);
			}
		}
	}
}
void add1(int i)
{
	for(int j=0;j<c[i];j++)
	{
		head=1,tail=cnt=0;
		for(int k=j;k<=m;k+=c[i])
		{
			d[++cnt]=dp[k];
			id[cnt]=k;
		}
		for(int k=1;k<=cnt;k++)
		{
			while(head<=tail&&q[head].x<k-lim[i]) head++;
			while(head<=tail&&q[tail].v<=d[k]-k*v[i]) tail--;
			q[++tail]=(node){k,d[k]-k*v[i]};
			dp[id[k]]=max(dp[id[k]],q[head].v+k*v[i]);
		}
	}
}
int main()
{
//	freopen("1.txt","r",stdin);
	scanf("%d",&T);
	while(T--)
	{
		scanf("%d%d%d",&n,&m,&Q);
		for(int i=1;i<=n;i++) scanf("%d",&c[i]);
		for(int i=1;i<=n;i++) scanf("%lld",&v[i]);
		for(int i=1;i<=n;i++) scanf("%d",&lim[i]);
		blen=sqrt(n),t=(n+blen-1)/blen;
		for(int i=1;i<=t;i++)
		{
			st[i]=(i-1)*blen+1,ed[i]=blen*i;
		}
		ed[t]=n;
		for(int i=1;i<=t;i++)
		{
			for(int j=st[i];j<=ed[i];j++) pos[j]=i;
		}
		for(int i=0;i<=t+1;i++)
		{
			for(int j=0;j<=t+1;j++)
			{
				for(int k=0;k<=m;k++)
				{
					f[i][j][k]=0;
				}
			}
		}
		for(int i=t;i>0;i--)
		{
			add(0,i,0,i+1,st[i],ed[i]);
		}
		for(int len=t;len>0;len--)
		{
			for(int i=1;i+len<=t+1;i++)
			{
				int j=i+len;
				add(i,j,i-1,j,st[i],ed[i]);
			}
		}
		ll ans1=0,ans2=0;
		while(Q--)
		{
			ll l,r,fl=0;
			scanf("%lld%lld",&l,&r);
			l=(ans1+l-1)%n+1,r=(ans1+r-1)%n+1;
			if(l>r) swap(l,r);
 			int x=pos[l]-1,y=pos[r]+1;
//			printf("%d %d %d %d\n",l,r,x,y);
			for(int i=0;i<=m;i++)
			{
				dp[i]=f[x][y][i];
			}
			ans1=ans2=0;
			for(int i=st[pos[l]];i<l;i++)
			{
				add1(i);
			}
			for(int i=r+1;i<=ed[pos[r]];i++)
			{
				add1(i);
			}
			ans1=ans2=0;
			for(int i=1;i<=m;i++)
			{
				ans1+=dp[i];
				ans2^=dp[i];
			}
			ans1%=mod;
			printf("%lld %lld\n",ans1,ans2);
		}
	}
	return 0;
}
```
