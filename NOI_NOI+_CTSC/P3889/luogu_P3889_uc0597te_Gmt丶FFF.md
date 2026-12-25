神奇的题目。

可以用 oier 的直觉感受到这题需要用数据结构，那先想想乱搞的分块吧。

设 $K$ 为块长。

对于询问 $\left[l,r\right]$，我们将询问拆成两种，散块对区间外的贡献与整块对区间外的贡献。

对于散块，我们先将询问离线下来，然后从左往右扫描，对于一个数 $a_i$，枚举其所有因子，然后再枚举所有因子的倍数来更新答案，那么我们就可以 $O(1)$ 查询一个数对一个区间的贡献了，可以知道，一个数只用一次枚举倍数，所以总时间复杂度为调和级数，所以时间复杂度为 $O(nK+\frac{n^2}{K})$。注意还要从右到左扫描一次。

而对于整块，我们也将询问离线下来，先预处理出每一个块的因数，对于一个数 $a_i$，枚举其所有因数，然后枚举所有块，看这个块有没有这个因数，如果有，那就更新答案，因为每个因数更新了一次后就不用更新了，数字数量共有 $n$ 种，时间复杂度仍然为 $O(nK+\frac{n^2}{K})$。注意还要从右到左扫描一次。

总时间复杂度即为 $O(nK+\frac{n^2}{K})$，

~~前端时间做了很多 lxl 的分块题，这题不卡常都不习惯了。~~

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
using namespace std;
int cnwr,wr[40];
inline int read()
{
	char ch=getchar();
	int sum=0;
	while(ch<'0'||ch>'9')ch=getchar();
	while(ch>='0'&&ch<='9')sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar();
	return sum;
}
inline void write(int x)
{
	if(x==0)putchar('0');
	while(x)wr[++cnwr]=x%10,x/=10;
	while(cnwr)putchar(wr[cnwr--]^48);
}
const int N=1e5+5;
const int K=316;
const int M=K+5;
const int T=N/K+5;
int n,m,a[N],B[N],L[T],R[T],res[N];
vector<int>p1[N],p2[N],p3[N],p4[N];
struct node
{
	int l,r;
}q[N];
void init()
{
	n=read();
	for(int i=1;i<=n;i++)a[i]=read(),B[i]=i/K+1;
	for(int i=1;i<=B[n];i++)L[i]=max(1,(i-1)*K),R[i]=min(n,i*K-1);
	m=read();
}
namespace solve1
{
	int t[N],ans[N];
	bool vis[N];
	void update(int x)
	{
		if(vis[x])return;
		vis[x]=1;
		for(int i=x;i<=N-5;i+=x)ans[i]=max(ans[i],x);
	}
	void solve()
	{
		for(int i=1;i<=n;i++)
		{
			if(!vis[a[i]])
			{
				for(int j=1;j*j<=a[i];j++)
				{
					if(a[i]%j==0)
					{
						if(j*j!=a[i])update(a[i]/j);
						update(j);
					}
				}
			}
			int len=p1[i].size();
			for(int j=0;j<len;j++)
			{
				int x=p1[i][j];
				int l=q[x].l,r=min(q[x].r,R[B[l]]);
				for(int k=l;k<=r;k++)res[x]=max(res[x],ans[a[k]]);
				r=q[x].r,l=max(q[x].l,L[B[r]]);
				for(int k=l;k<=r;k++)res[x]=max(res[x],ans[a[k]]);
			}
		}
		for(int i=1;i<=N-5;i++)ans[i]=t[i]=vis[i]=0;
		for(int i=n;i>=1;i--)
		{
			if(!vis[a[i]])
			{
				for(int j=1;j*j<=a[i];j++)
				{
					if(a[i]%j==0)
					{
						if(j*j!=a[i])update(a[i]/j);
						update(j);
					}
				}
			}
			int len=p2[i].size();
			for(int j=0;j<len;j++)
			{
				int x=p2[i][j];
				int r=q[x].r,l=max(q[x].l,L[B[r]]);
//				cout<<x<<" "<<l<<" "<<r<<" "<<ans[7]<<endl;
				for(int k=l;k<=r;k++)res[x]=max(res[x],ans[a[k]]);
				l=q[x].l,r=min(q[x].r,R[B[l]]);
				for(int k=l;k<=r;k++)res[x]=max(res[x],ans[a[k]]);
			}
		}
	}
}
namespace solve2
{
	int ans[T];
	bool vis[N],pri[T][N];
	void update(int x,int y,bool flag)
	{
		if(vis[y])return;
		vis[y]=1; 
		if(!flag)for(int i=B[x]+1;i<=B[n];i++){if(pri[i][y]){ans[i]=max(ans[i],y);}}
		else for(int i=1;i<B[x];i++)if(pri[i][y])ans[i]=max(ans[i],y);
	}
	void solve()
	{
		for(int i=1;i<=B[n];i++)
		{
			for(int j=L[i];j<=R[i];j++)
			{
				for(int k=1;k*k<=a[j];k++)
				{
					if(a[j]%k==0)
					{
						pri[i][a[j]/k]=1;
						pri[i][k]=1;
					}
				}
			}
		}
		for(int i=1;i<=n;i++)
		{
			if(!vis[a[i]])
			{
				for(int j=1;j*j<=a[i];j++)
				{
					if(a[i]%j==0)
					{
						if(j*j!=a[i])update(i,a[i]/j,0);
						update(i,j,0);
					}
				}
			}
			int len=p1[i].size();
			for(int j=0;j<len;j++)
			{
				int x=p1[i][j];
				int l=B[q[x].l]+1,r=B[q[x].r]-1;
				for(int k=l;k<=r;k++)res[x]=max(res[x],ans[k]);
			}
		}
		for(int i=1;i<=N-5;i++)vis[i]=0;
		for(int i=1;i<=B[n];i++)ans[i]=0;
		for(int i=n;i>=1;i--)
		{
			if(!vis[a[i]])
			{
				for(int j=1;j*j<=a[i];j++)
				{
					if(a[i]%j==0)
					{
						if(j*j!=a[i])update(i,a[i]/j,1);
						update(i,j,1);
					}
				}
			}
			int len=p2[i].size();
			for(int j=0;j<len;j++)
			{
				int x=p2[i][j];
				int l=B[q[x].l]+1,r=B[q[x].r]-1;
				for(int k=l;k<=r;k++)res[x]=max(res[x],ans[k]);
			}
		}
	}
}
int main()
{
//	freopen("data.in","r",stdin);
//	freopen("data.out","w",stdout);
	init();
	for(int i=1;i<=m;i++)
	{
		res[i]=1;
		q[i].l=read(),q[i].r=read();
		p1[q[i].l-1].push_back(i);
		p2[q[i].r+1].push_back(i);
	}
	solve1::solve();
	solve2::solve();
	for(int i=1;i<=m;i++)write(res[i]),putchar('\n');
	return 0;
}
```
