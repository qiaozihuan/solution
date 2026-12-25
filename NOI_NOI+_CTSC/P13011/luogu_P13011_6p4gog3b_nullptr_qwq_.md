不妨设询问的 $x<y$，而 $x=y$ 是平凡的，答案为 $n!$。令 $lst_i$ 表示上一个 $j<i,a_j>a_i$。从 $x$ 跳父亲的过程要参考 $lst,nxt$，很难，但是左链往下跳拥有很简洁的性质。考虑由 $y$ 跳左链跳到 $x$ 上。关键性质是一个左链上的 $lst_i$ 一定是相等的。

枚举 $lst_y=p$，考虑 $[p+1,y]$ 的部分，由于从右往左每次是连剩余前缀的最大值，不难发现 $i$ 在 $y$ 开头的左链上当且仅当 $a_i$ 是 $[p+1,y]$ 的前缀最大值。因此我们只关心 $x$ 是否是 $[p+1,y]$ 的前缀最大值。由于内外独立，所以根据相对大小关系，内部只需要看成一个 $y-p-1$ 大小的排列。这时 $x$ 成为的概率就是 $\frac{1}{x-p}$，即它的前缀大小。再考虑外面选取 $[p,y]$ 的方案数，此时 $p,y$ 的值必然确定，得到答案是：$\sum_{i=0}^{x-1}\frac{n!}{(y+1-\max(i,1))!}\frac{(y-i-1)!}{x-i}$。直接写是 $\mathcal O(Tn)$。

$45$ 分代码：

``` cpp
int calc(int n,int k){// length=n, kth is prefix max
	return 1ll*fac[n]*inv[k]%mod;
}
for(int i=0;i<x;++i)inc(ans,1ll*fac[i==0?n-y:n-1-y+i]*C(n,i==0?n-y:n-1-y+i)%mod*calc(y-i-1,x-i)%mod);
```

容易化简为 $\sum \frac{1}{(y-i)(y-i+1)(x-i)}$。注意到 $\frac{1}{x(x+y)}=\frac{1}{y}(\frac{1}{x}-\frac{1}{x+y})$，然后把 $\frac{1}{(x-i)(y-i)}$ 变换求和顺序看成 $\frac{1}{i(i+y-x)}$，可以转化成前面的形式。此时直接预处理 $\frac{1}{i}$ 的前缀和即可快速查询 $f(n,k)=\sum_{i=1}^n\frac{1}{i(i+k)}$。这样查询是 $\mathcal O(1)$，时间复杂度 $\mathcal O(T+\max n)$。


代码中对 $i=0$ 特殊计算了。
```cpp
namespace combi{
	int fac[maxn],ifac[maxn],inv[maxn],pre[maxn];
	void init(const int N){
		fac[0]=ifac[0]=inv[0]=1;
		F(i,1,N)fac[i]=1ll*fac[i-1]*i%mod;
		ifac[N]=qpow(fac[N],mod-2);
		dF(i,N-1,1)ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
		F(i,1,N)inv[i]=1ll*ifac[i]*fac[i-1]%mod;
		F(i,1,N)pre[i]=add(pre[i-1],inv[i]);
	}
	inline int C(const int n,const int m){
		if(m>n||n<0||m<0) return 0;
		return 1ll*fac[n]*ifac[m]%mod*ifac[n-m]%mod;
	}
}
using namespace combi;
int qsum(int l,int r){ return sub(pre[r],pre[l-1]); }
int query(int n,int k){
	return 1ll*inv[k]*sub(qsum(1,n),qsum(k+1,n+k))%mod;
}
int n,x,y;
void solve(){
	cin>>n>>x>>y;
	if(x==y)return cout<<fac[n]<<'\n',void();
	if(x>y)swap(x,y);
	int ans=1ll*fac[n-y]*C(n,y)%mod*fac[y-1]%mod*inv[x]%mod;
	inc(ans,1ll*sub(query(x-1,y-x),query(x-1,y-x+1))*fac[n]%mod);
	cout<<ans<<'\n';
}
```
