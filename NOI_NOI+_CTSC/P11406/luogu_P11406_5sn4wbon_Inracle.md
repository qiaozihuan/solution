出题人怎么卡空间，坏。

### Step 1

所以我们先考虑**不卡空间**怎么做，用 st 表就可以，令 $dp_{i,j}$ 为从 $i$ 开始取 $2^j$ 个不交的和为 $0$ 的区间后，最右边那个的右端点 $+1$ 在哪里。

首先得到前缀和数组 $s_0,s_2,⋯,s_N$，然后对于一个 $i$，我们找到它右边第一个 $j$ 使得 $s_i=s_j$。这说明可以取区间 $[i+1,j]$。在 st 表上连一个 $i+1\to j+1$，如果没有这样的 $j$，就连 $i+1\to N+2$。

这里可以按前缀和大小为第一关键字，下标为第二关键字排序后，对相邻两个，如果前缀和相同就连上。然后**倒着取一个 $\min$**，这样就得到了 st 表第一层，再处理完它。

对于每个询问，直接从 $L$ 开始跳，跳到大于 $R$ 为止（跳到 $R+1$ 是可以的，所以 st 表最大值要取 $N+2$），看一共跳的次数，就是最多的和为 $0$ 的不交区间个数。

时间复杂度 $O((N+Q) \log N)$，空间复杂度 $O(N \log N)$。但是出题人只给了 $\text{20MB}$，是过不了的。

### Step 2

注意到，我们使用的是二进制倍增，虽然时间复杂度优，但是需要 $\log_2 N$ 层。所以我们搞一个**幂底数多一点的 st 表**，比如本人就用了 $16$ 进制倍增（令 $dp_{i,j}$ 为从 $i$ 开始取 $16^j$ 个不交的和为 $0$ 的区间后，最右边那个的右端点 $+1$ 在哪里）。

那么这样（上面举的例）就只需要开 $6$ 层的 st 表了。写法和正常的差不多，只是倍增每层要尝试去跳 $15$ 次，而时空都允许通过！

### Step 3

然后就是代码。

```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db long double
#define Pii pair<int,int>
#define fi first
#define se second
#define inline
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

using namespace std;
const int N=4e5+10;
const int rp=1e6+10;

int n,m,ans,b[N],dp[N][6]; ll p[N];
char buf[rp],*p1=buf,*p2=buf;

inline int read()
{
	int x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline char read_ch()
{
	char c=0;
	while((!isalpha(c))&&(!isdigit(c))) c=gc();
	return c;
}

inline bool cmp(int q,int w) {return p[q]!=p[w]?p[q]<p[w]:q<w;}

inline void rmq()
{
	for(int i=1;i<6;++i)
		for(int j=1;j+(1<<(i*4))-1<=n;++j)
			dp[j][i]=dp[dp[dp[dp[dp[dp[dp[dp[dp[dp[dp[dp[dp[dp[dp[dp[j][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1]][i-1];
	//16进制，所以套了16层（（（
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin>>n; int l,r;
	for(int i=1;i<=n+2;++i)
		for(int j=0;j<6;++j)
			dp[i][j]=n+2;//初始化成 n+2，避免越界
	for(int i=1;i<=n;++i)
		cin>>p[i],p[i]+=p[i-1],b[i]=i;
	sort(b,b+n+1,cmp);//按前缀和大小为第一关键字，下标为第二关键字排序
	for(int i=0;i<n;++i)
		if(p[b[i]]==p[b[i+1]]) dp[b[i]+1][0]=b[i+1]+1;//相邻，前缀和相等，是最近的 i 和 j
	for(int i=n-1;i>=1;--i) dp[i][0]=min(dp[i][0],dp[i+1][0]);
	rmq();//预处理倍增
	cin>>m;
	while(m--)
	{
		cin>>l>>r; ans=0;
		for(int i=5;i>=0;--i)
			for(int j=1;j<=15;++j)
				if(dp[l][i]<=r+1)
				{
					ans+=(1<<(i*4)); l=dp[l][i];//因为是16进制，所以加2^(i*4)次方
					if(l>r) break;//跳过去了
				}
		cout<<ans<<"\n";
	}
	return 0;
}
//这个死抓住幼稚不放的傻瓜 蓦然回首时已在舞台正中央
//还是没人听到求救吗 空荡荡的夜幕下说不出的话
```
