# 思路
模拟赛时场除 $2$ 没写逆元挂了，之后发现和题解都不一样，所以来提供一种简单的方法。

考虑到题目要求是**严格**上升子序列，所以如果前面取了一个数 $x$，后面的 $x$ 一定都不能取。转换下题意，每次操作同时将 $i$ 插入队列的左边与右边，这时候你会发现，当你取了 $[1,n]$ 的数（也就是插在前面的那部分）的一个时，后面与之对应的数必然取不到，反之亦然。所以此时直接跑最长上升子序列就能得到第一问的答案。

接着你会发现，如果在求最长上升子序列时让树状数组同时维护最大值的个数，那么最后的答案应该是 $ans2\times 2^{k-ans1}$ 次的，因为不属于最长上升子序列的 $k-ans1$ 个数随便放左边还是右边都合法。

但这样仍会出现一个问题，按题意来说，$1$ 号元素是不进行插入的，所以理应只有一个，但这样就会出现最长上升子序列包含，与不包含 $1$ 号元素两种情况。因为不包含 $1$ 时，$1$ 应该多除 $2$（$1$ 是固定的改不了）。所以考虑将 $1$ 也复制一遍（注意不是前后都插入），这样做的好处是不管包不包含 $1$ 你都应该多除一个 $2$。原因为：
1. 包含时，会在计算最长上升子序列时多算一倍。
2. 不包含时，会在计算可以随便左右放的时候多算一倍。

树状数组维护最长上升子序列没什么难度，就不再过多赘述。

```cpp
/*
	Luogu name: Symbolize
	Luogu uid: 672793
*/
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define x first
#define y second
#define rep1(i,l,r) for(register int i=l;i<=r;++i)
#define rep2(i,l,r) for(register int i=l;i>=r;--i)
#define rep3(i,x,y,z) for(register int i=x[y];~i;i=z[i])
#define rep4(i,x) for(auto i:x)
#define debug() puts("----------")
const int N=4e5+10;
const int inf=0x3f3f3f3f3f3f3f3f;
const int mod=1e9+7;
using namespace std;
int n,h[N],b[N],a[N];
pii tr[N],f[N],ans;
deque<int> q;
int read()
{
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f*x;
}
int power(int a,int b,int p)
{
	int ans=1;
	while(b)
	{
		if(b&1) ans=ans*a%p;
		a=a*a%p;
		b>>=1;
	}
	return ans;
}
int lowbit(int x){return x&-x;}
void add(int x,pii k)
{
	while(x<=2*n)
	{
		if(tr[x].x<k.x) tr[x]=k;
		else if(tr[x].x==k.x) tr[x].y=(tr[x].y+k.y)%mod;
		x+=lowbit(x);
	}
	return;
}
pii query(int x)
{
	pii ans=make_pair(0,0);
	while(x)
	{
		if(ans.x<tr[x].x) ans=tr[x];
		else if(ans.x==tr[x].x) ans.y=(ans.y+tr[x].y)%mod;
		x-=lowbit(x);
	}
	return ans;
}
signed main()
{
//	freopen("queue.in","r",stdin);
//	freopen("queue.out","w",stdout);
	n=read();
	rep1(i,1,n) b[i]=h[i]=read();
	sort(b+1,b+n+1);
	int idx=unique(b+1,b+n+1)-b-1;
	rep1(i,1,n) h[i]=lower_bound(b+1,b+n+1,h[i])-b;
	rep1(i,1,n) a[n-i+1]=a[n+i]=h[i];
	rep1(i,1,2*n)
	{
		f[i]=query(a[i]-1);
		f[i].x=(f[i].x+1)%mod;
		if(f[i].x==1) f[i].y=1;
		add(a[i],f[i]);
//		cout<<a[i]<<' '<<f[i].x<<' '<<f[i].y<<endl;
	}
	rep1(i,1,2*n)
	{
		if(ans.x<f[i].x) ans=f[i];
		else if(ans.x==f[i].x) ans.y=(ans.y+f[i].y)%mod;
	}
	cout<<ans.x<<' '<<ans.y*power(2,mod-2,mod)%mod*power(2,n-ans.x,mod)%mod<<"\n";
	return 0;
}

```
