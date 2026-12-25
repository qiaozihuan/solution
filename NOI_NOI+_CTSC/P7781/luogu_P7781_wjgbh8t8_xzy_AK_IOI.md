神秘式子题。


#### 思路分析

先想 $n$ 的答案。

观察样例 $1$，发现答案等于钦定 $k$ 个位置一定变换，则其答案为逆序对数乘上 $2^{n-k}$，因为其他 $n-k$ 个位置可选可不选。

考虑想一种多项式复杂度的做法。考虑拆贡献，将每对位置的贡献拆开来算。

则分类讨论，设 $a_i < a_j$，则需要让 $j<i$ 可以产生贡献。

#### 若一开始 $j<i$

- 若 $i,j$ 位置不变，枚举其他 $n-2$ 个位置是否被钦定，因为 $i,j$ 可钦定可不钦定，故答案为 $4\sum \binom{n-2}{k}k!$
- 若 $j$ 变 $i$ 不变，先枚举它去哪儿，再选其他的位置，则答案为 $2\sum\binom{n-3}{k-1}k!(i-2)$
- 若 $i$ 变 $j$ 不变，则同理答案为 $2\sum\binom{n-3}{k-1}k!(n-j-1)$
- 若 $i$ 跑到 $j$ 的位置去了，$j$ 往左跑了，答案为 $\sum\binom{n-3}{k-1}k!(j-1)$
- 若 $j$ 跑到 $i$ 的位置去了，$i$ 往右跑了，答案为 $\sum\binom{n-3}{k-1}k!(n-i)$
- 若 $i,j$ 均跑到其他 $n-2$ 个位置去了，考虑先确定那两个位置，再确定其他的，答案为 $\sum\binom{n-4}{k-2}\binom{n-2}{2}k!$


#### 若一开始 $i<j$

- 若 $i,j$ 互换，枚举其他 $n-2$ 个位置是否被钦定，因为 $i,j$ 一定要钦定，故答案为 $\sum \binom{n-2}{k}k!$
- 若 $j$ 变 $i$ 不变，先枚举它去哪儿，再选其他的位置，则答案为 $2\sum\binom{n-3}{k-1}k!(i-1)$
- 若 $i$ 变 $j$ 不变，则同理答案为 $2\sum\binom{n-3}{k-1}k!(n-j)$
- 若 $i$ 跑到 $j$ 的位置去了，$j$ 往左跑了，答案为 $\sum\binom{n-3}{k-1}k!(j-2)$
- 若 $j$ 跑到 $i$ 的位置去了，$i$ 往右跑了，答案为 $\sum\binom{n-3}{k-1}k!(n-i-1)$
- 若 $i,j$ 均跑到其他 $n-2$ 个位置去了，答案为 $\sum\binom{n-4}{k-2}\binom{n-2}{2}k!$


发先可以把关于 $k$ 的项先拎出来，发现有三种情况，记 $dp_n=\sum \binom{n-2}{k}k!$，记 $f_n=\sum \binom{n-3}{k-1}k!$，记 $g_n=\sum \binom{n-4}{k-2}k!$。


则发现 $j<i$ 的答案为 $4\times dp_n+(3n+i-j-7)f_n+\binom{n-2}{2}g_n$。

$i<j$ 的答案为 $dp_n+(3n+i-j-5)f_n+\binom{n-2}{2}g_n$。


直接计算可以做到 $\mathcal{O}(n^3)$，拆一下关于 $i,j$ 的式子可以做到 $\mathcal{O}(n^2)$。


考虑快速计算 $dp,f,g$，由于 $\binom{a}{b}=\binom{a-1}{b}+\binom{a-1}{b-1}$，则发现它们能相互递推，具体地：

 $$f_n=dp_n-dp_{n-1}$$
 $$g_n=f_n-f_{n-1}$$


而 $dp$ 是好求的，因为 $\binom{n-2}{k}k!=\frac{(n-2)!}{(n-2-k)!}$，则可以直接建立递推关系为 $dp_n=1+(n-2)dp_{n-1}$。


然后发现瓶颈在于枚举 $i$ 或 $j$，但是可以发现当 $i<j$ 时枚举 $j$，$j<i$ 时枚举 $i$，然后树状数组维护可以做到 $\mathcal{O}(n \log n)$。

然后对于一般情况要加上后面的贡献，令 $h_i$ 为 $i+1 \sim n$ 中的贡献以及 $1\sim i$ 对 $i+1\sim n$ 贡献和，则答案加上 $h_i\times dp_i$。


注意取模完整性。
#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e6+40;
const int M=10;
const db inf=1e18;
const int mod=20051131;
const db eps=1e-6;
struct BIT{
	int tr[N];
	void update(int x,int d){
		x+=2;
		while (x<=N-7) tr[x]+=d,tr[x]%=mod,x+=lowb(x);
	}
	int query(int x){
		x+=2;
		int ans=0;
		while (x) ans+=tr[x],x-=lowb(x);
		ans%=mod;
		return ans;
	}
}bit,bit1;

int a[N];
int n;
int fact[N],inv[N];
int g[N],f[N];
int h[N];
int dp[N];
int q_pow(int a,int b){
	int ans=1;while (b){if (b&1) ans=(ans*a)%mod;a=(a*a)%mod;b>>=1;}return ans;
}
int C(int n,int m){
	if (n<0 || m<0 || n<m) return 0;
	return fact[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	fact[0]=1;inv[0]=1;
	F(i,2,N-7){
		dp[i]=1+(i-2)*dp[i-1]%mod;
		f[i]=dp[i]-dp[i-1];
		g[i]=f[i]-f[i-1];
		f[i]%=mod;
		g[i]%=mod;
	}
	F(i,1,N-7){
		fact[i]=fact[i-1]*i%mod;
		inv[i]=q_pow(fact[i],mod-2);
	}
	cin>>n;
	F(i,1,n) cin>>a[i];
	R(i,n,1){
		h[i]=h[i+1]+bit.query(a[i]-1);
		h[i]%=mod;
		bit.update(a[i],1);
	}
	int now=0;
	F(i,0,N-1) bit.tr[i]=0;
	F(i,1,n) bit1.update(i,1);
	F(i,1,n){
		bit1.update(a[i],-1);
		now+=bit1.query(a[i]-1);
		now-=bit.query(n)-bit.query(a[i]-1);
		bit.update(a[i],1);
		h[i+1]+=now;
		h[i+1]%=mod;
	}
	F(i,0,N-1) bit.tr[i]=0;
	F(i,0,N-1) bit1.tr[i]=0;
	int s=0,s2=0;
	F(m,1,n){
		s+=bit.query(a[m]-1);
		s%=mod;
		int ans=0;
		ans+=s*dp[m];
		ans+=(C(m,2)-s)*dp[m]*4%mod;
		ans+=C(m,2)*C(m-2,2)%mod*g[m]%mod;
		ans+=f[m]%mod*3*m%mod*C(m,2)%mod;
		int f1=bit.query(n)*(m-7)%mod-bit.query(a[m]-1)*(m-7)%mod;
		f1-=bit1.query(n)-bit1.query(a[m]-1);
		int f2=bit.query(a[m]-1)*(-m-5)%mod;
		f2+=bit1.query(a[m]-1);
		s2+=f1+f2;
		s2%=mod;
		ans+=s2*f[m]%mod;
		ans+=h[m+1]%mod*dp[m+2]%mod;
		ans=(ans%mod+mod)%mod;
		cout<<ans<<'\n';
		bit.update(a[m],1);
		bit1.update(a[m],m);
	}
	return 0;
}
```
