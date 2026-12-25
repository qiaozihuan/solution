oh no，怎么不用容斥。





#### 思路分析


提供一种容斥做法。

注意到最小权值一定 $\le 2$，分类讨论。

若权值可等于 $1$，那么一定存在 $a_i=1$，此时我们枚举所有 $a_i=1$ 的 $i$ 作为开头，然后方案数乘一个组合数即可。

否则权值等于 $2$，继续分讨，若第一个数和第二个数相同，设其为 $i$，那么要求后续不存在两个 $i$ 靠在一起，方案数为 $\binom{S-a_i}{a_i-2}\frac{(S-a_i)!}{\prod_{i\not=j} a_j!}$，你考虑说把其余的 $S-a_i$ 个数后面放一个 $i$，然后就赋到那个数上，就是第一个组合数。

若第一个和第二个不同，设第一个为 $i$，第二个为 $j$，则后面不存在 $i$ 后面紧挨着一个 $j$ 的情况，直接做并不是很好做（吗？），考虑容斥，设有 $k$ 个挨在一起的 $i,j$，则容斥系数为 $(-1)^k$，方案数为 $\frac{(S-k-2)!}{\prod_{k\not=i,j}a_k! (a_i-1-k)!(a_j-1-k)!}$。


直接做是 $\mathcal{O}(n^2k)$ 的，有 $32$ 分，预处理 $\frac{1}{a_i!}$ 可以省掉一个 $n$，一顿拆式子可以把 $i,j$ 分别拆开，然后用一个前缀和可以算出答案，总复杂度 $\mathcal{O}(k)$。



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
#define lowb(x) (x&(-x))
#define G(x,k,b) (x*k+b)
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=1e7+10;
const int M=30;
const int mod=998244353;
const int inf=1e18;
int n,T;
int a[N];
int fact[N],inv[N];
int sum[N];
int q_pow(int a,int b){
	int ans=1;
	while (b){
		if (b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
/*
5 10
4 5 10 3 7
*/
inline int C(int n,int m){
	if (n<0 || m<0 || n<m) return 0;
//	if (n<=3 && m<=3)cout<<n<<' '<<m<<' '<<fact[n]*inv[m]%mod*inv[n-m]%mod<<'\n';
	return fact[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	fact[0]=inv[0]=1;
	F(i,1,N-1) fact[i]=fact[i-1]*i%mod;
	inv[N-1]=q_pow(fact[N-1],mod-2);
	R(i,N-2,1) inv[i]=inv[i+1]*(i+1)%mod;
	cin>>T;
	while (T--){
		cin>>n;
		int S=0;
		F(i,1,n) cin>>a[i],S+=a[i];
		F(i,0,S-1) sum[i]=0;
		if (n==1){
			cout<<1<<'\n';
			continue;
		}
		bool p1=0;
		F(i,1,n){
			if (a[i]==1) p1=1;
		}
		int ans=0;
		int G=1;
		F(i,1,n) G=G*inv[a[i]]%mod;
		if (p1){
			F(i,1,n){
				if (a[i]==1){
					int ph=fact[S-1];
					ph=ph*G%mod*fact[a[i]]%mod;
					ans+=ph;
					ans%=mod;
				}
			}
			cout<<ans<<'\n';
			continue;
		}
		F(i,1,n) F(k,0,a[i]-1){
			sum[k]=(sum[k]+fact[a[i]]*inv[a[i]-1-k])%mod;
		}
		F(i,1,n){
			F(k,0,a[i]-1){
				int ph=fact[S-2-k]*inv[k]%mod*G%mod*(k&1?-1:1)%mod
				*fact[a[i]]%mod*inv[a[i]-1-k]%mod;
				ans=ans+ph*(sum[k]-fact[a[i]]*inv[a[i]-1-k]%mod);
				ans%=mod;
			}
		}
		F(i,1,n){
			if (a[i]<2) continue; 
			int qh=C(S-a[i],a[i]-2);
			qh=qh*fact[S-a[i]]%mod;
			qh=qh*G%mod*fact[a[i]]%mod;
			ans+=qh;
			ans%=mod;
		}
		cout<<(ans%mod+mod)%mod<<'\n';
	}
	return 0;
}

```
