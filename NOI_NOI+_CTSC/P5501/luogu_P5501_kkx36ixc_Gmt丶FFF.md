明显是数据结构问题，如果用主席树会很难满足条件，所以考虑用莫队。

对于加入一个数 $x$，若区间小于 $x$ 的数个数为 $y$，大于 $x$ 的数的和为 $z$，那么贡献即为 $x\times(y+1)+z$。

$y,z$ 都可以用树状数组维护，那么在跑莫队的过程用树状数组即可。

但是很明显复杂度为 $O(n\sqrt n\log n)$，会炸，考虑二次离线消掉 $\log n$。

对于 $f(i,\left [  1,i\right ] )$，可以直接从 $1$ 枚举到 $i$，枚举的过程中维护树状数组处理贡献，找到小于 $x$ 的数的个数与大于 $x$ 的数的和，然后维护前缀和即可。

对于 $f(k,\left[1,i\right])$，进行二次离线，要使查询为 $O(1)$，只能利用值域分块，维护块的前缀和与块内前缀和，查询即为块内前缀和与块的前缀和的和（后缀和同理），维护为 $O(sqrt(n))$，扫描线扫一遍即可。

注意一个细节：

每个点入队与出队有一个基础值，即为 $x\times(y+1)+z$ 中的 $+1$，然而在增加前缀贡献与删除前缀贡献的抵消下会将这个基础值，所以要在第一次离线跑莫队时维护一遍区间和（也可以最后前缀和）。

扫描线查询答案与维护答案复杂度都为 $O(\sqrt n)$，树状数组维护前缀和的复杂度为 $O(n\log n)$，总复杂度为 $O(n\sqrt n)$。

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm> 
#define int long long
using namespace std;
const int N=5e5+5;
const int K=707;
const int M=500000;
int B=707;
int wr[25],cnwr;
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
int a[N],n,m,k,p[N],cnt,sum[N],ans[N],res[N],f1[N],f2[N];
namespace fk
{
	int pre1[N],pre2[N],suf1[N],suf2[N],L[N],R[N],b[N];
	void init()
	{
		for(int i=1;i<=M;i++)b[i]=i/B+1;
		for(int i=1;i<=b[M];i++)L[i]=max(1ll,(i-1)*B),R[i]=min(M,i*B-1);
	}
	void add(int x)
	{
		for(int i=b[x];i<=b[n];i++)pre1[i]++;
		for(int i=x;i<=R[b[x]];i++)pre2[i]++;
		for(int i=b[x];i>=1;i--)suf1[i]+=x;
		for(int i=x;i>=L[b[x]];i--)suf2[i]+=x;
	}
	inline int search(int x)
	{
		int sum=0;
		if(b[x+1]==b[x])sum+=suf2[x+1];
		sum+=suf1[b[x]+1];
		if(b[x-1]==b[x])sum+=pre2[x-1]*x;
		sum+=(pre1[b[x]-1]+1)*x;
//		cout<<x<<" "<<b[x]<<" "<<suf1[b[x]+1]<<" ??? "<<pre1[b[x]-1]<<endl;
		return sum;
	}
}
struct node2
{
	int opt,name,l,r;
};
vector<node2>v[N];
struct node
{
	int name,l,r;
}q[N];
bool cmp(node x,node y)
{
	if(p[x.l]==p[y.l])
	{
		if(p[x.l]&1)return x.r<y.r;
		else return x.r>y.r;
	}
	return p[x.l]<p[y.l];
}
inline int lowbit(int x)
{
	return x&(-x);
}
void update1(int x,int k)
{
	while(x<=M)
	{
		f1[x]+=k;
		x+=lowbit(x);
	}
}
void update2(int x,int k)
{
	while(x)
	{
		f2[x]+=k;
		x-=lowbit(x);
	}
}
int search1(int x)
{
	int sum=0;
	while(x)
	{
		sum+=f1[x];
		x-=lowbit(x);
	}
	return sum;
}
int search2(int x)
{
	int sum=0;
	while(x<=M)
	{
		sum+=f2[x];
		x+=lowbit(x);
	}
	return sum;
}
signed main()
{
//	freopen("data.in","r",stdin);
	n=read(),m=read();
	for(int i=1;i<=n;i++)a[i]=read(),p[i]=i/K+1;
	for(int i=1;i<=m;i++)q[i]={i,read(),read()};
	if(n<=1000)B=M; 
	for(int i=1;i<=n;i++)
	{
		sum[i]=sum[i-1]+search2(a[i]+1)+(search1(a[i]-1)+1)*a[i];
		update1(a[i],1);
		update2(a[i],a[i]);
	}
	sort(q+1,q+1+m,cmp);
	q[0]={0,1,0};
	for(int i=1;i<=m;i++)
	{
		int l=q[i-1].l,r=q[i-1].r;
		int x=q[i].l,y=q[i].r;
		ans[i]=sum[y]-sum[r]+sum[x-1]-sum[l-1];
		if(l<x)v[y].push_back({-1,i,l,x-1});
		else if(l>x)v[y].push_back({1,i,x,l-1});
		if(r<y)v[l-1].push_back({-1,i,r+1,y});
		else if(r>y)v[l-1].push_back({1,i,y+1,r});
		while(l<x)ans[i]-=a[l++];
		while(l>x)ans[i]+=a[--l];
		while(r<y)ans[i]+=a[++r];
		while(r>y)ans[i]-=a[r--];
//		cout<<l<<" "<<r<<" "<<x<<" "<<y<<" "<<i<<" "<<ans[i]<<endl;
	}
	fk::init();
	for(int i=0;i<=n;i++)
	{
		if(i)fk::add(a[i]);
		int len=v[i].size();
		for(int j=0;j<len;j++)
		{
			int opt=v[i][j].opt,name=v[i][j].name,l=v[i][j].l,r=v[i][j].r;
			int num=0;
			for(int s=l;s<=r;s++)num+=fk::search(a[s]);
//			cout<<i<<" "<<l<<" "<<r<<" "<<num<<endl;
			ans[name]+=opt*num;
		}
	}
	for(int i=1;i<=m;i++)ans[i]+=ans[i-1],res[q[i].name]=ans[i];
	for(int i=1;i<=m;i++)write(res[i]),putchar('\n');
	return 0;
}
/*
2 3
1 2
1 1
2 2
1 2
*/
```
