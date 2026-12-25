题意就是区间加并对 $p$ 取模，求 $\sum_{i=l}^{r-1}[a_i > a_{i+1}]$。

考虑差分，令 $b_i = a_i - a_{i-1}$。

**因为是在模 $p$ 的意义下的，所以我们可以搞一下使 $b$ 满足 $0 \le b_i < p$**。

这个时候令 $c_i = \sum_{j=1}^{i}b_j$，即前缀和的 $b$，有 $a_i \equiv c_i\pmod p$，那么对着取模后的 $c$ 做和对着原来的 $a$ 做是等价的。

因为有 $0 \le b_i < p$，即 $0 \le c_i - c_{i-1} <p$ 这个东西，非常美妙地，你会发现：

**当且仅当存在 $k(k \in \Z^+)$ 使得 $c_i< kp \le c_{i+1}$ 时，有 $c_i \bmod p > c_{i+1} \bmod p$，计一次。**

而且因为 $0 \le c_i - c_{i-1} <p$，所以**至多只会有一个** $k(k \in \Z^+)$ 使得 $c_i< kp \le c_{i+1}$。

这就很好做了，因为 $(c_l,c_r]$ 之间，所有 $kp(k \in \Z^+)$ 都会造成恰好一次贡献，所以通过 $c_l,c_r$ 算出 $k$ 的个数即可，使用树状数组，时间复杂度 $O(n \log n)$。

:::info[代码]
短短的代码。好哦。

```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db double
#define ldb long double
#define Pii pair<int,int>
#define fi first
#define se second
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

using namespace std;
const int N=1e5+10;
const int rp=1e6+10;

int n,m,mod,p[N]; ll b[N],c[N];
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

inline void upd(int x,ll v)
{
	if(b[x]+v>=mod) v-=mod; b[x]+=v;//保证 b 小于 p
	while(x<=n) c[x]+=v,x+=x&-x;
}

inline ll get(int x)
{
	ll v=0;
	while(x) v+=c[x],x-=x&-x;
	return v;
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>mod; int op,l,r,x;
	for(int i=1;i<=n;++i)
		cin>>p[i],upd(i,((p[i]-p[i-1])%mod+mod)%mod);//差分
	while(m--)
	{
		cin>>op>>l>>r;
		if(op==1) cin>>x,x%=mod,upd(l,x),upd(r+1,mod-x);
		else cout<<get(r)/mod-get(l)/mod<<"\n";//kp in (c_l,c_r]
	}
	return 0;
}
```
:::
