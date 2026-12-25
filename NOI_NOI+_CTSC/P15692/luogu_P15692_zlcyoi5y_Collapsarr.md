一个神秘做法，考虑对于值域 $2^d$ 进行分治，观察到对于一个值域上的分治区间，若其低 $k$ 位互不相同，则其 $(k,d]$ 位相同，于是考虑令 $f_{0/1,x}$ 表示在某一个分治区间内，选择了偶/奇个数，其异或值的低 $k$ 位为 $x$ 的方案数，具体的 $k$ 依据值域区间而定。

观察到在每一层进行 FWT 和 IFWT 是复杂度瓶颈，考虑直接维护每一层 $f$ FWT 后的结果 $F$，只需要在最后整体进行一次 IFWT 即可。现在需要解决值域从 $2^{k}$ 扩张到 $2^{k+1}$ 后的 $F$，根据 FWT 的定义有 $F_{i}=\sum_{j}(-1)^{|i\cap j|}f_j$，分讨一下值域第 $k+1$ 位的值：

1. 若第 $k+1$ 位为 $0$，此时所有的 $x$ 在 $2^k$ 和 $2^{k+1}$ 同值，于是 $F'_{x}=F'_{x+2^k}=F_x$。
2. 若第 $k+1$ 位为 $1$，此时需要考虑 $i$ 的取值，故而有 $(F'_x,F'_{x+2^k})=(F_x,(-1)^iF_{x})$

对于每一层扩张一下值域后点乘即可，不会写 FWT 也可以，分析得时间复杂度为 $O(2^dd)$。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
#define int long long
#define double long double
#define uint unsigned int
#define intt __int128
#define pbds __gnu_pbds
#define mpr make_pair
#define endl '\n'

inline int read()
{
	int x = 0,f = 1;
	char ch = getchar();
	while('0'>ch||ch>'9')
	{
		if(ch=='-')
		{
			f = -1;
		}
		ch = getchar();
	}
	while('0'<=ch&&ch<='9')
	{
		x = (x<<3) + (x<<1) + (ch ^ 48);
		ch = getchar();
	}
	return x * f;
}

const int inf = 1e18,N = 1ll<<17,mod = 998244353,inv2 = (mod + 1) >> 1;

int n,ans,a[N],cnt[N],p[N];

inline int add(int x,int y)
{
	return (x+y>=mod)?(x+y-mod):(x+y);
}

inline int sub(int x,int y)
{
	return (x>=y)?(x-y):(x-y+mod);
}

inline int power(int x,int y)
{
	int ans = 1;
	while(y)
	{
		if(y&1)
		{
			ans = ans * x % mod;
		}
		x = x * x % mod,y >>= 1;
	}
	return ans;
}

inline vector<array<int,2>> slove(int l,int r)
{
	if(l==r)
	{
		int c = cnt[l],op = c&1?mod-1:1;
		return {{add(p[c],op)*inv2%mod,sub(p[c],op)*inv2%mod}};
	}
	int mid = (l+r)>>1,len = mid - l + 1;
	auto F = slove(l,mid),G = slove(mid+1,r);
	vector<array<int,2>> H(len<<1);
	for(int i = 0;i<len;i++)
	{
		int x = F[i][0] * G[i][0] % mod;
		int y = F[i][1] * G[i][1] % mod;
		int z = F[i][0] * G[i][1] % mod;
		int w = F[i][1] * G[i][0] % mod;
		H[i] = {add(x,y),add(z,w)},H[i+len] = {sub(x,y),sub(w,z)};
	}
	return H;
}

signed main()
{
	cerr<<fixed<<setprecision(6);
	auto START = chrono::high_resolution_clock::now();
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	n = read(),p[0] = 1;
	for(int i = 1;i<=n;i++)
	{
		cnt[a[i]=read()]++,p[i] = p[i-1] * 3 % mod;
	}
	auto F = slove(0,N-1);
	for(auto [x,y] : F)
	{
		ans = (ans + x + y) % mod;
	}
	cout<<ans*power(N,mod-2)%mod<<endl;
	auto END = chrono::high_resolution_clock::now();
	chrono::duration<double> ELAPSED = END - START;
	cerr<<"Use Time: "<<ELAPSED.count()<<" seconds."<<endl;
	return 0;
}
```
