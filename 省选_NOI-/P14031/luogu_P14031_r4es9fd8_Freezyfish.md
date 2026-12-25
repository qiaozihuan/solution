考场最后没调出来，气晕在厕所。
## 思路
观察到特殊的建图方式，考虑逆序对性质。

容易发现联通块一定是一个区间。也就是说如果 $i$ 与 $j$ 构成逆序对，那么 $k(i<k<j)$ 要么与 $i$ 成逆序对，要么与 $j$ 成逆序对。

下文所说“合法”，即导出子图联通。

先考虑 $S=\emptyset$。

就是你任意一种排列都是合法的，第 $i$ 个位置贡献就是 $a_i^k$，$k$ 是 $p_i$ 与前面的逆序对数。也就是考虑插维护相对大小，如果你前 $i-1$ 的总贡献为 $res$，考虑第 $i$ 个数字会在前面的排列排第几，即新贡献为 $res\times(1+a_i^1+a_i^2+\dots+a_i^{i-1})$。

那么总贡献为 $\prod_{i=1}^{n}(1+a_i^1+a_i^2+\dots+a_i^{i-1})$，这个等比数列你可以预处理。

然后考虑有要钦定某个位置必须合法怎么办？

考虑什么情况会使得前 $i-1$ 个位置不合法，但是加上第 $i$ 个位置后就合法了？是不是就是说前面会有某个位置 $j$，他前后两部分的数字不产生逆序对（即前 $j$ 个位置为 $j$ 的排列），然后 $p_i$ 小于等于 $j$ 与前 $j$ 个数字产生逆序对。

设 $f_i$ 表示考虑维护到前 $i$ 个数相对大小，并且最后一个位置必须合法的贡献，你就枚举刚才说的 $j$，也就是让前 $j$ 个数也合法，并且他前后值域不相交。$p_i$ 可以选 1 到 $j$，答案乘上 $(a_i^{i-1}+\dots+a_i^{i-j})$，那么 $j+1$ 到 $i-1$ 之间的数值域也在 $j+1$ 到 $i-1$ 后随便排，贡献就和上面的 $S$ 为空是相似。

于是我们有递推式：$f_i=\sum_{j=1}^{i-1}(f_j\times (a_i^{i-1}+\dots+a_i^{i-j})\times sum_{i+1,j-1})$。

其中 $sum_{l,r}$ 就排列在 $l$ 到 $r$ 之间时的所有贡献，预处理。

而当你的 $S_i=1$ 时，你钦定了他一定合法，而这个位置他可选可不选，所以乘 2。（好笑吗，考场脑子昏了，没想到这个）

计算答案的时候就考虑最后一个合法的位置在哪里，再让后面随便选，即乘上 $sum_{i+1,n}$。
## 代码
```cpp
#include<bits/stdc++.h>
// #pragma GCC optimize(3)
#define pii pair<int,int>
#define vec vector<int>
#define mat vector<vec>
#define int long long
#define ull unsigned long long
#define ld long double
using namespace std;
inline int read()
{
	int t=1,x=0;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-') t=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=x*10+ch-'0';
		ch=getchar();
	}
	return t*x;
}
const int N=5010,mod=998244353;

bool s[N];
int a[N];
int n;
int qp[N][N],inq[N];
int sum[N][N];
inline int qmi(int a,int b)
{
	int res=1;
	while(b)
	{
		if(b&1)res=(res*a)%mod;
		b>>=1;
		a=(a*a)%mod;
	}
	return res;
}

inline int A(int k,int i,int j)//这个就是a[k]^i+...+a[k]^(i-j)
{
	if(!a[k])//特判
	{
		if(j==0) return 1;
		return 0;
	}
	if(a[k]==1)
	{
		return i-j+1;
	}
	// cout<<(qmi(x,i+1)-qmi(x,j)+mod)%mod<<"\n";
	return (qp[k][i+1]-qp[k][j]+mod)*inq[k]%mod/*qmi((x-1+mod)%mod,mod-2)%mod*/;
}
inline void init(int n)
{
	for(int i=1;i<=n;i++)
	{
		qp[i][0]=1;
		for(int j=1;j<=n;j++)qp[i][j]=qp[i][j-1]*a[i]%mod;//a[i]^j
		inq[i]=qmi((a[i]-1+mod),mod-2);
		// sum[i][i]=1;
		
		
	}
	for(int i=1;i<=n;i++)
	{
		
		sum[i][i-1]=1;
		for(int j=i;j<=n;j++)
		{
			sum[i][j]=sum[i][j-1]*A(j,j-i,0)%mod;
			
		}
	}
}

int f[N];


// int

void solve()
{
	n=read();
	for(int i=1;i<=n;i++)a[i]=read();
	init(n+1);
	int all=0;
	for(int i=1;i<=n;i++)
	{
		f[i]=s[i]=0;
		char c;
		cin>>c;
		if(c=='1')s[i]=1;
		all+=s[i];
	}
	int ans=0;
	// for(int i=1;i<=n;i++){	ans=ans*A(i,i-1,0)%mod;  }
	f[1]=1;
	if(s[1])f[1]=2;
	for(int i=2;i<=n;i++)
	{
		for(int j=i-1;j;j--)
		{
			f[i]=(f[i]+f[j]*A(i,i-1,i-j)%mod*sum[j+1][i-1])%mod;
		}
		if(s[i])
		{
			f[i]=f[i]*2%mod;
		}
	}
	for(int i=1;i<=n;i++)
	{
		ans=(ans+f[i]*sum[i+1][n]%mod)%mod;
	}
	printf("%lld\n",ans);
	
	
}

signed main()
{
	// freopen("sequence3.in","r",stdin);
	// freopen("sequence2.out","w",stdout);
	int t=read();
	while(t--)
	{
		solve();
	}
	return 0; 
} 
/*
1
3
1 1 1
001


考虑到贡献与排列本身有关，于是先固定排列，看那些是合法的。（实则好像正解不能这么想）

对于一个排列生成的图，你可以知道那些前缀子图是合法的，设这个集合为 A，那么合法的 T 就是 S交A 的所有子集，贡献就是 2^|交集大小|*边权之积。

考虑一下这个逆序对连边有什么性质，

就是你只需找到前面第一个大于 ai 的 aj，那么 i~j 一定是联通的。

可以先考虑 S=gummu 怎么做，也就是每个排列均合法，怎么算贡献？

考虑从前往后维护相对大小，第 i 个数有 i 个空隙插入，对应的贡献分别是 1,a,a^2....a^(i-1)，等比数列。

正解也是这样？

记录 f[i][j] 表示考虑到第 i 位，最前面一次的的端点在 j 的贡献。

因为一个合法的排列是要求没有端点（即 f[i][i]）的。

但你这个只能对于固定 T 比较好做，那咋办？

可不可以钦定他的子集第一次由 1 变 0 的位置？后面的贡献随便？

记一位？如果你想上一个 j，就等价于这中间所有值位 最大值开始的倒序数。

因为你合法，所以最后一个数不能为最大值，只要都满足这个，那你最后一定是合法的。


*/
```
