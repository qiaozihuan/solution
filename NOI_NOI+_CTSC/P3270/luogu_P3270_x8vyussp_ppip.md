以下 $n$ 均为输入的 $n$ 减去 $1$，即排除 B 神。

同时我们定义 $r_i$ 为排在 B 神前的同学个数，即 $R_i-1$。

先将题目分解为两部分：求 $f_k$ 表示 $m$ 个集合，每个从 $n$ 同学中随机选择 $r_i-1$ 个，求并集大小为 $k$ 的方案数；以及对于每个题目，求 $\sum_{i=1}^{U_i} (u-i)^{r_i}i^{n-r_i}$。答案为这两部分所有数值乘起来。

第二部分求出该前缀和的前 $n-2$ 项然后使用连续值的拉格朗日插值做到 $O(mn\log n)$，$\log n$ 是因为需要计算快速幂。

前半部分，我们考虑求出所有的 $f$ 值。

我们修改 $f_k$ 的含义为集合正好为一个指定的大小为 $k$ 的集合，这样最终乘上 $\binom{n}{k}$ 即可。

设 $g_k$ 为最终答案为指定的一个大小为 $k$ 的集合的子集的方案数。显然有 $g_i=\sum_{j=0}^i \binom{i}{j} f_j$，使用二项式反演即可得到 $f_i=\sum_{j=0}^{i}\binom ij(-1)^{i-j}g_j$。所以我们求出 $g$ 即可通过卷积求出 $f$。

根据定义，$g_i=\prod_j\binom i{r_j}=\frac{i!^n}{\prod_jr_j!(i-r_j)!}$。显然只有 $\prod_j(i-r_j)!$ 是困难的。考虑如何算这个。

有两种方法：

1. 记其为 $h_i$，不难发现 $\frac{h_i}{h_{i-1}}=\prod_j(i-r_j)$，也就是说对于每个 $i$ 我们能算出右边这堆东西就能递推出 $h_i$。可以使用分治 NTT 求出右边这个多项式，然后多点求值，把所有 $i$ 带进去就能算出右边的所有值了。复杂度 $O(n\log ^2n)$。
2. 考虑取模数的一个原根 $g$，可以认为我们要求 $\sum_{j}\log_g((i-r_j)!)$，这个我们可以求出 $O(n)$ 范围内的 $\log_g(x!)$，然后答案为 $[x^i](\sum_{j}x^{r_j})(\sum_{k=0}^n x^k\log_g(k!))$，可以通过一次卷积求得。$\log_g(k!)$ 则可以使用 BSGS 算出每个质数的对数，再进行欧拉筛求出 $\log_g(k)$，再进行一次前缀和得出。复杂度 $O(\sqrt{\frac{np}{\ln n}}+n\log n)$，本题 $p=10^9+7$。

多点求值和卷积均可支持任意模数，但是做法二需求模数 $p$ 有原根。

此部分复杂度不在瓶颈，总复杂度为 $O(mn\log n)$。

以下代码为做法二。

**警告：该代码为多人共同完成，包含大量可能引人不适的内容，请谨慎阅读。**

```cpp
#include<bits/stdc++.h>
#include<complex>
#define ll long long
#define vi vector<int>
#define pb push_back
#define pii pair<int,int>
#define pb push_back
#define mp make_pair
#define S second
#define GREAT_MOD 1000000007
#define GREAT_PHI GREAT_MOD-1
using namespace std;
#define int long long
#define mod GREAT_MOD
int qpow(int b, int e) {
    return e ? e & 1 ? qpow(b * b % mod, e >> 1) * b % mod : qpow(b * b % mod, e >> 1) : 1;
}
namespace IntrepidDuck {

#define mod GREAT_MOD
constexpr int G=5; // baka
constexpr int GREAT_BLOCK_SIZE_1=10000,GREAT_BLOCK_SIZE_2=100001;
int A[GREAT_BLOCK_SIZE_1+5], iA[GREAT_BLOCK_SIZE_1+5], B[GREAT_BLOCK_SIZE_2+5], mark[101], LN[101];

unordered_map<int, int> M;

int qpow(int b, int e) {
    return e ? e & 1 ? qpow(b * b % mod, e >> 1) * b % mod : qpow(b * b % mod, e >> 1) : 1;
}

int EXP(int x) {
    return qpow(G, x);
}

int ln(int x) {
    return LN[x];
}
void init() {
    A[0] = iA[0] = B[0] = 1;
	int awa=qpow(G,mod-2);
    for (int i = 1; i <= GREAT_BLOCK_SIZE_1; i++) {
        A[i] = A[i - 1] * G % mod;
        iA[i] = iA[i - 1] * awa % mod;
    }
    for (int i = 1; i < GREAT_BLOCK_SIZE_2; i++) {
        B[i] = B[i - 1] * A[GREAT_BLOCK_SIZE_1] % mod;
        M[B[i]] = i;
    }
    vector<int> V;
    for (int i = 2; i <= 100; i++) {
        if (!mark[i]) {
            V.push_back(i);
            for (int j = 0; j < GREAT_BLOCK_SIZE_1; j++) {
                if (M.count(i * iA[j] % mod)) {
					LN[i] = (M[i * iA[j] % mod] * GREAT_BLOCK_SIZE_1 + j) % (mod - 1);
                    break;
                }
            }
        }
        for (auto j : V) {
            if (i * j > 100) {
                break;
            }
            mark[i * j] = 1;
            LN[i * j] = (LN[i] + LN[j]) % (mod - 1);
            if (i % j == 0) {
                break;
            }
        }
    }
}
#undef mod
}
// baka code starts
using IntrepidDuck::init;
using IntrepidDuck::ln;
using IntrepidDuck::EXP;

const int N=1029;int MOD;
int r[N];ll A[N],B[N],C[N],D[N],E[N],F[N];
struct Poly{
    int f[N],g[N],p,P;ll mod;
    ll ksm(ll x,ll y){
        if(!y)return 1;
        ll res=ksm(x,y/2);
        res=res*res%mod;
        if(y&1)res=res*x%mod;
        return res;
    }
    void NTT(int *a,int n,int op){
        for(int i=0;i<n;i++)
            if(i<r[i])swap(a[i],a[r[i]]);
        for(int len=1;len<n;len*=2)
        {
            int w=ksm(op==1?p:P,(mod-1)/2/len);
            for(int i=0;i<n;i+=len*2)
            {
                int W=1;
                for(int j=i;j<i+len;j++,W=1ll*W*w%mod)
                {
                    int tp=1ll*W*a[j+len]%mod;
                    a[j+len]=(a[j]-tp+mod)%mod;
                    a[j]=(a[j]+tp)%mod;
                }
            }
        }
    }void solve(int n)
    {
        p=3;P=ksm(3,mod-2);
        NTT(f,n,1);NTT(g,n,1);//cerr<<n<<"?\n";
        for(int i=0;i<n;i++)f[i]=1ll*f[i]*g[i]%mod;
		NTT(f,n,-1);
        for(int i=0;i<n;i++)f[i]=1ll*f[i]*ksm(n,mod-2)%mod;
    }
}mul[3];
ll ksm(ll x,ll y){
    if(!y)return 1;
    ll res=ksm(x,y/2);
    res=res*res%MOD;
    if(y&1)res=res*x%MOD;
    return res;
}
void NAOTAN(int n,int m,int _MOD=GREAT_PHI)
{
    MOD=_MOD;
    for(int i=0;i<=n;i++)for(int j=0;j<3;j++)mul[j].f[i]=A[i];
    for(int i=0;i<=m;i++)for(int j=0;j<3;j++)mul[j].g[i]=B[i];
    for(m+=n,n=1;n<=m;n*=2);
    for(int i=0;i<n;i++)r[i]=(r[i>>1]>>1)+n/2*(i%2);
    mul[0].mod=998244353;
    mul[1].mod=1004535809;
    mul[2].mod=469762049;
    for(int i=0;i<3;i++)mul[i].solve(n);
    for(int i=0;i<=m;i++)
    {
        ll ans=0,X1=mul[0].f[i],x2=mul[1].f[i],x3=mul[2].f[i];
        ll k1=(x2-X1+mul[1].mod)*mul[1].ksm(mul[0].mod,mul[1].mod-2)%mul[1].mod;ll x4=X1+k1*mul[0].mod;
        ll k4=(x3-x4%mul[2].mod+mul[2].mod)%mul[2].mod*mul[2].ksm(mul[0].mod*mul[1].mod%mul[2].mod,mul[2].mod-2)%mul[2].mod;
        ans=x4%MOD+k4%MOD*mul[0].mod%MOD*mul[1].mod%MOD;ans%=MOD;
        C[i]=ans;
    }return;
}
void NAOTANT(int n,int m,int _MOD=GREAT_MOD)
{
    MOD=_MOD;
    for(int i=0;i<=n;i++)for(int j=0;j<3;j++)mul[j].f[i]=D[i];
    for(int i=0;i<=m;i++)for(int j=0;j<3;j++)mul[j].g[i]=E[i];
    for(m+=n,n=1;n<=m;n*=2);
    for(int i=0;i<n;i++)r[i]=(r[i>>1]>>1)+n/2*(i%2);
    mul[0].mod=998244353;
    mul[1].mod=1004535809;
    mul[2].mod=469762049;
    for(int i=0;i<3;i++)mul[i].solve(n);
    for(int i=0;i<=m;i++)
    {
        ll ans=0,X1=mul[0].f[i],x2=mul[1].f[i],x3=mul[2].f[i];
        ll k1=(x2-X1+mul[1].mod)*mul[1].ksm(mul[0].mod,mul[1].mod-2)%mul[1].mod;ll x4=X1+k1*mul[0].mod;
        ll k4=(x3-x4%mul[2].mod+mul[2].mod)%mul[2].mod*mul[2].ksm(mul[0].mod*mul[1].mod%mul[2].mod,mul[2].mod-2)%mul[2].mod;
        ans=x4%MOD+k4%MOD*mul[0].mod%MOD*mul[1].mod%MOD;ans%=MOD;
        F[i]=ans;
    }return;
}
int cnt[N];ll fac[N];const int mod=GREAT_MOD;
inline ll niyuan(ll x){return qpow(x,mod-2);}
int U[N+5],R[N+5];
int mian(int m,int n,int k)
{
    init();fac[0]=1;
    for(int i=1;i<=N-5;i++)fac[i]=fac[i-1]*i%mod;
    int mx=0, res=1;
	for(int i=0;i<=m;i++)cnt[i]=0;
	for(int i=1;i<=n;i++){int x;x=R[i]-1;cnt[x]++;mx=max(mx,x);res=res*fac[x]%mod;}
	A[0] = 0;
	B[0] = cnt[0];
	for (int i = 1; i <= m; i++) {
		A[i] = (ln(i) + A[i - 1]) % (mod - 1);
		B[i] = cnt[i];
	}
	NAOTAN(m*2,m*2);
	for(int i=0;i<=m;i++)
		if(i<mx)D[i]=0;
		else D[i] = qpow(fac[i],n)*niyuan(EXP(C[i])) % mod;
	for (int i = 0; i <= m; i++) {
		D[i] = D[i] * niyuan(fac[i]) % mod;
	}
	for(int i=0;i<=m;i++)
		E[i]=(mod+(i%2==0?1:mod-1)*niyuan(fac[i]))%mod;
	mul[0] = mul[1] = mul[2] = {};
	NAOTANT(m*2,m*2);
	return k<mx?0:F[k]*fac[m]%mod*qpow(fac[m-k]*res%mod,mod-2)%mod;
}
#undef int
// baka code ends
namespace qwq {
constexpr int Spp{1<<20};
char buf[Spp],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,Spp,stdin),p1==p2)?EOF:*p1++)
template <typename T>
void read(T &x) {
	char c;int f{1};
	do x=(c=getchar())^48;
	while (!isdigit(c)&&c!='-');
	if (x==29) f=-1,x=0;
	while (isdigit(c=getchar()))
		x=(x*10)+(c^48);
	x*=f;
}
template <typename T,typename ...Args>
void read(T& x,Args&... args) {read(x);read(args...);}
constexpr int b6e0(GREAT_MOD);
int n,m,k;
int y[N+5],G[N+5],F[N+5];
int calc(int u,int r) {
    int ans{0};
    for (int i{1};i<=min(u,n+2);++i) {
        ans=(ans+1LL*qpow(u-i,r-1)*qpow(i,n-r+1))%b6e0;
        y[i]=ans;
    }
    if (u<=n+2) return y[u];
    ans=0;
    for (int i{1};i<=n+2;++i)
        ans=(ans+1LL*qpow(-1,n+2-i)*y[i]%b6e0*qpow(u-i,b6e0-2)%b6e0*G[i-1]%b6e0*G[n+2-i])%b6e0;
    for (int j{1};j<=n+2;++j) ans=1LL*ans*(u-j)%b6e0;
    return ans;
}
int main() {
	read(n,m,k);
	F[0]=1;
    for (int i{1};i<=n;++i) F[i]=1LL*F[i-1]*i%b6e0;
    G[n]=qpow(F[n],b6e0-2);
    for (int i{n};i>=1;--i) G[i-1]=1LL*G[i]*i%b6e0;
	for (int i{1};i<=m;++i) {
		read(U[i]);
	}
	for (int i{1};i<=m;++i) {
		read(R[i]);
	}
	--n;
	int ans(mian(n,m,n-k));
	cerr<<ans<<endl;
	for (int i{1};i<=m;++i) ans=1LL*ans*calc(U[i],R[i])%b6e0;
	cout<<(ans+b6e0)%b6e0<<endl;
	return 0;
}
}
int main() {return qwq::main();}
```
