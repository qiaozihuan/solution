分块大法好。

直接分块，记录 $f_{i,j}$ 为第 $i$ 块到下标为 $j$ 最近两数差的绝对值的最小值，我们先将块内所有元素排序，然后查询时对于 $l,r$ 在同一块，由于元素已排好，直接暴力找下标在 $l$ 到 $r$ 内的，然后找最小相邻两数之差即可。若不在同一块，我们先对于边角料对整块的贡献，可以直接查询 $f$ 数组，对于边角料之间的贡献，直接双指针暴力跑，将两边边角料归并起来以后找相邻两数之差最小值。

至于维护 $f$ 数组，我们先求出一个块对一个点的贡献，那么对于每一个块，我们拿另一个块的数一起跑双指针，将两边归并起来，求块对点的贡献即为原块的最小值与点在块中的前驱后继差的最小值中的最小值。求出块对点的贡献后，用前缀最小值即可找到一个块对于另一个块的前驱或后继的贡献，再跑一遍前缀最小值即可求得区间块对一个块前缀的共献，再求出块与块之间的贡献，即可求出 $f$ 数组，具体实现可以看代码。

时间复杂度：$O(n\sqrt n)$。

```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
using namespace std;
const int N=1e5+5;
const int K=316;
const int M=N/K+5;
int cnwr,wr[40];
inline void write(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(!x)putchar('0');
	while(x)wr[++cnwr]=x%10,x/=10;
	while(cnwr)putchar(wr[cnwr]^48),cnwr--; 
}
inline int read()
{
	char ch=getchar();
	int sum=0;
	bool f=0;
	while(ch<'0'||ch>'9')f|=(ch=='-'),ch=getchar();
	while(ch>='0'&&ch<='9')sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar();
	return f?-sum:sum;
}
char s1;
int n,m,b[N],L[M],R[M],f[M][N],q[N],cnt,p[N],s[N],pre[N],suf[N];
bool vis[N];
struct node
{
	int name,data;
}a[N];
char s2;
bool cmp(node x,node y)
{
	return x.data<y.data;
}
inline int solve1(int l,int r)
{
	cnt=0;
	for(int i=L[b[l]];i<=R[b[l]];i++)if(a[i].name>=l&&a[i].name<=r)q[++cnt]=a[i].data;
	int ans=1e9;
	for(int i=2;i<=cnt;i++)if(q[i]-q[i-1])ans=min(ans,q[i]-q[i-1]);
	return ans;
}
inline int solve2(int l,int r)
{
	cnt=0;
	int x=L[b[l]],y=L[b[r]];
	while(x<=R[b[l]]&&y<=R[b[r]])
	{
		if(a[x].data<a[y].data)
		{
			if(a[x].name<l)x++;
			else q[++cnt]=a[x++].data;
		}
		else 
		{
			if(a[y].name>r)y++;
			else q[++cnt]=a[y++].data;
		}
	}
	while(x<=R[b[l]])
	{
		if(a[x].name<l)x++;
		else q[++cnt]=a[x++].data;
	}
	while(y<=R[b[r]])
	{
		if(a[y].name>r)y++;
		else q[++cnt]=a[y++].data;
	}
	int ans=1e9;
	for(int i=2;i<=cnt;i++)if(q[i]-q[i-1])ans=min(ans,q[i]-q[i-1]);
	if(b[l]+1<b[r])ans=min(ans,min(f[b[r]-1][l],f[b[l]+1][r]));
	return ans;
}
int main()
{
//	freopen("data.in","r",stdin);
//	freopen("data.out","w",stdout);
//	cerr<<(((&s1)-(&s2))>>20);
	n=read();m=read();
	for(int i=1;i<=n;i++)a[i]={i,read()},b[i]=i/K+1;
	for(int i=1;i<=b[n];i++)L[i]=max(1,(i-1)*K),R[i]=min(n,i*K-1),sort(a+L[i],a+R[i]+1,cmp); 
	for(int i=1;i<=b[n];i++)
	{	
		for(int k=i-1;k>=1;k--)
		{
			cnt=0;
			int l=L[i],x=L[k];
			while(l<=R[i]&&x<=R[k])
			{
				if(a[l].data<a[x].data)q[++cnt]=a[l].data,p[a[l++].name]=cnt,vis[cnt]=0;
				else q[++cnt]=a[x++].data,vis[cnt]=1;
			}
			while(l<=R[i])q[++cnt]=a[l].data,p[a[l++].name]=cnt,vis[cnt]=0;
			while(x<=R[k])q[++cnt]=a[x++].data,vis[cnt]=1;
			int ans=1e9;
			for(int j=L[k]+1;j<=R[k];j++)if(a[j].data-a[j-1].data)ans=min(ans,a[j].data-a[j-1].data);
			int num=-1e9;
			for(int j=1;j<=cnt;j++)
			{
				if(vis[j])num=q[j];
				pre[j]=num;
			}
			num=2e9;
			for(int j=cnt;j>=1;j--)
			{
				if(vis[j])num=q[j];
				suf[j]=num;
			}
			for(int j=L[i];j<=R[i];j++)
			{
				f[k][j]=ans;
				if(q[p[j]]-pre[p[j]])f[k][j]=min(f[k][j],q[p[j]]-pre[p[j]]);
				if(suf[p[j]]-q[p[j]])f[k][j]=min(f[k][j],suf[p[j]]-q[p[j]]);
			}
			for(int j=L[i]+1;j<=R[i];j++)f[k][j]=min(f[k][j],f[k][j-1]);
			if(k+1!=i)for(int j=L[i];j<=R[i];j++)f[k][j]=min(f[k][j],min(f[k+1][j],f[k][L[i]-1]));
		}
	}
	for(int i=b[n];i>0;i--)
	{
		for(int k=i+1;k<=b[n];k++)
		{
			cnt=0;
			int l=L[i],x=L[k];
			while(l<=R[i]&&x<=R[k])
			{
				if(a[l].data<a[x].data)q[++cnt]=a[l].data,p[a[l++].name]=cnt,vis[cnt]=0;
				else q[++cnt]=a[x++].data,vis[cnt]=1;
			}
			while(l<=R[i])q[++cnt]=a[l].data,p[a[l++].name]=cnt,vis[cnt]=0;
			while(x<=R[k])q[++cnt]=a[x++].data,vis[cnt]=1;
			int ans=1e9;
			for(int j=L[k]+1;j<=R[k];j++)if(a[j].data-a[j-1].data)ans=min(ans,a[j].data-a[j-1].data);
			int num=-1e9;
			for(int j=1;j<=cnt;j++)
			{
				if(vis[j])num=q[j];
				pre[j]=num;
			}
			num=2e9;
			for(int j=cnt;j>=1;j--)
			{
				if(vis[j])num=q[j];
				suf[j]=num;
			}
			for(int j=L[i];j<=R[i];j++)
			{
				f[k][j]=ans;
				if(q[p[j]]-pre[p[j]])f[k][j]=min(f[k][j],q[p[j]]-pre[p[j]]);
				if(suf[p[j]]-q[p[j]])f[k][j]=min(f[k][j],suf[p[j]]-q[p[j]]);
			}
			for(int j=R[i]-1;j>=L[i];j--)f[k][j]=min(f[k][j],f[k][j+1]);
			if(k-1!=i)for(int j=L[i];j<=R[i];j++)f[k][j]=min(f[k][j],min(f[k-1][j],f[k][R[i]+1]));
		}
	}
	for(int i=1;i<=m;i++)
	{
		int l=read(),r=read(),ans;
		if(b[l]==b[r])ans=solve1(l,r);
		else ans=solve2(l,r);
		write(ans);
		putchar('\n');
	}
	return 0;
}
```
