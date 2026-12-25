哈希表好厉害！

#### 思路

一个朴素的转移是 $f_{l,r}$ 表示只剩下 $\left[l,r\right]$ 这段区间的最小操作次数，无解就是 $\inf$。

转移显然就是从 $f_{l,k}$ 或 $f_{z,r}$ 转移过来，如果可以快速判断一个串是否在区间里出现过，复杂度可以直接做到 $n^3$。

先说一下如何知道串 $\left[l,r\right]$ 是否在区间里出现过，考虑对于每个串，看左边和右边第一个与其一样的，没有就不行，假设当前区间为 $\left[l,r\right]$，左边第一个与之一样的就为 $\left[x,y\right],y < l$，那么所有 $L \le x,R = l-1$ 的都可以转移，右边同理。

我们直接枚举长度 $len$，然后通过哈希来看两个串是否相等，然后将相等的一起看就好了，我们可以通过哈希表将其下标缩到很小，以求左边第一个为例，我们枚举 $j$，如果有以 $j$ 为左端点的区间，那么取一下 $mx_{ha_j}$，有以 $j$ 为右端点的区间，那么更新 $mx_{ha_{j-len+1}}$，其中 $mx_i$ 表示 $ha_j$ 为 $i$ 的左端点最大为多少，$ha_j$ 为区间 $\left[l,l+len-1\right]$ 哈希值在离散化后的值，右边也是同理。

这一部分复杂度是 $O\left(n^2\right)$ 的。

考虑优化一下 `dp`，一个显然的，如果左端点或者右端点固定，随着长度增大，操作次数是单调不增的，所以对于 $f_{l,r}$ 肯定是找到最大的 $k$ 和最小的 $z$，然后 $f_{l,r} = \min\left(f_{z,r}+1,f_{l,k}+1\right)$。

区间从大到小跑，然后合法的 $z,k$ 是单调的，所以直接定义 $L_i,R_i$，分别表示左端点为 $i$ 时合法的 $L_i$，右端点为 $i$ 时合法的 $R_i$，每一个移动次数不超过 $n$，所以这一部分复杂度是 $O\left(n^2\right)$ 的。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const ll N = 5e3+10,B = 233,B1 = 23333,mod = 1e9+7,mod1 = 998244353,M = 1e9;
const int M1 = 95317;
int n,m,mx[N],z;
ll v1[M1+N],ly[N],ha[N],ha1[N],b[N],b1[N],x;
int f[N][N],v2[M1+N],T1[N],g[N][N],G[N][N];
int L[N],R[N],ans,o; 
int cnt2;
string s,s1;
signed main()
{
//	freopen("string.in","r",stdin);
//	freopen("string.out","w",stdout);
	cin >> s >> s1; n = s.size(); m = s1.size(); s = ' '+s,s1 = ' '+s1;
	b[0] = b1[0] = 1;
	for(int i = 1;i <= n;i++) b[i] = b[i-1]*B%mod,b1[i] = b1[i-1]*B1%mod1;
	for(int i = 1;i <= n;i++) ha[i] = (ha[i-1]*B%mod+s[i])%mod,ha1[i] = (ha1[i-1]*B1%mod1+s[i])%mod1;
	for(int j = 1;j <= n;j++)
		for(int len = 1;len <= n;len++)
			G[j][len] = n+1;
	for(int len = 1;len <= n-m;len++)
	{
		cnt2 = 0;
		for(int j = 1;j <= n-len+1;j++)
		{
			ly[j] = (ha[j+len-1]-ha[j-1]*b[len]%mod+mod)%mod+(ha1[j+len-1]-ha1[j-1]*b1[len]%mod1+mod1)%mod1*M;
			x = (ly[j]%M1*(ly[j]%M1)+ly[j]%M1*B+B1)%M1;
			while(v1[x] && v1[x] != ly[j]) x++;
			if(!v1[x]) v1[x] = ly[j],v2[x] = ++cnt2,T1[cnt2] = x;
			ly[j] = v2[x];//哈希表太强啦 
		}
		for(int j = 1;j <= cnt2;j++) mx[j] = 0;
		for(int j = 1;j <= n;j++)
		{
			if(j <= n-len+1) g[j][len] = mx[ly[j]];
			if(j >= len) mx[ly[j-len+1]] = max(mx[ly[j-len+1]],j-len+1);
		}
		for(int j = 1;j <= cnt2;j++) mx[j] = n+1;
		for(int j = n;j >= 1;j--)
		{
			if(len <= j) G[j][len] = mx[ly[j-len+1]];
			if(j <= n-len+1) mx[ly[j]] = min(mx[ly[j]],j+len-1);
		}
		for(int j = 1;j <= cnt2;j++) v1[T1[j]] = 0;
	}
	for(int i = 1;i <= n;i++)
		for(int j = i;j <= n;j++)
			f[i][j] = 1e9;  f[1][n] = 0;
	for(int i = 1;i <= n;i++) R[i] = n,L[i] = 1;
	for(int len = n-1;len >= m;len--)
	{
		for(int j = 1;j <= n-len+1;j++)
		{
			z = j+len-1;//解决f(j,z)
			//g是看左边的，也就是删右边,G同理，就是看右边删左边 
			while(R[z] > z && g[z+1][R[z]-z] < j) R[z]--;//显然这个是单调的 
			if(z < R[z]) f[j][z] = min(f[j][z],f[j][R[z]]+1);
			while(L[j] < j && z < G[j-1][j-L[j]]) L[j]++;
			if(L[j] < j) f[j][z] = min(f[j][z],f[L[j]][z]+1);
		}
	} ans = 1e9;
	for(int i = 1;i <= n-m+1;i++)
	{
		o = 0;
		for(int j = 1;j <= m;j++)
			if(s[i+j-1] != s1[j]){ o = 1; break; }
		if(!o) ans = min(ans,f[i][i+m-1]);
	} if(ans == 1e9) ans = -1;
	print(ans); flush();
	return 0;
}
```
