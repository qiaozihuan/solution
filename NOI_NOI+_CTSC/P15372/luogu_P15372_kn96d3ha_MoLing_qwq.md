我们先来证明一个结论：

::::info[结论&证明]

- 能量定理：

$$
E(l,r)=\varphi(\prod_{i=l}^r s_i)
$$

为证明之，我们需要一些引理：

- 引理·欧拉函数倒数和：记 $\psi(n)=\sum_{d\mid n}\frac{1}{\varphi(d)}$。若 $n$ 无平方因子，则：

$$
\psi(n)=\frac{n}{\varphi(n)}
$$

考虑到 $\varphi(n)$ 为积性函数，其倒数也为积性函数。设 $n=p_1p_2\dots p_k$（$p_i$ 互不相同），则

$$
\psi(n)=\prod\psi(p_i)=\prod(1+\frac{1}{p_i-1})=\frac{\prod p_i}{\prod (p_i-1)}
$$

写的好看一点，就是 $\frac{n}{\varphi(n)}$。

记 $Q(n)=\prod_{p\mid n}p$，即只保留 $n$ 的每个质因子各一个，这些质因子之积。

- 引理·$\Psi$ 函数：

$$
\Psi(x,y)=\psi(Q(\gcd(x,y)))=\frac{Q(\gcd(x,y))}{\varphi(Q(\gcd(x,y)))}
$$

考虑到 $\mu^2(d)$ 在 $d$ 有平方因子时为 $0$，否则为 $1$。对 $d\mid \gcd(x,y)$ 求和，只需考虑无平方因子的 $d$，就是 $Q(\gcd(x,y))$ 的全体因数。

---

现在证明能量定理。计算 $E(l,r)$，考虑每个质因子 $p$ 的贡献。

- 若 $p$ 在 $s_{l\dots r}$ 中未出现（出现，指作为某个数的质因子），那么没有贡献；
- 若 $p$ 在 $s_{l\dots r}$ 中的 $k$ 个数（$k\ge 1$）中出现（一个 $s_i$ 有多个 $p$ 作为质因子，只算在一个数中出现），那么 $p$ 的贡献分为两部分：初值 $\varphi(s_i)$，合并贡献 $\Psi$。
- 对于初值，$p$ 首先对 $E(l,r)$ 贡献 $\nu_p(\prod_{i=l}^r s_i)$ 个 $p$（$\nu_p(n)$ 是 $n$ 中质因子 $p$ 的个数）。由于取了 $\varphi$，每个数中的出现，给 $\varphi(s_i)$ 带来 $\frac{p-1}{p}$ 的贡献，直接乘到最终的 $E$ 中，共有 $(\frac{p-1}{p})^k$ 的贡献。
- 对于合并，在 $s_{l\dots r}$ 中的 $k$ 个数中出现，导致有 $k-1$ 次合并的 $\gcd(x,y)$ 中有质因子 $p$。记 $Q(\gcd(x,y))=z$，则 $\nu_p(z)=1$。考虑合并总贡献是 $\psi(z)=\prod(1+\frac{1}{p_i-1})$，则由 $p$ 带来的贡献是 $\frac{p}{p-1}$。一共合并 $k-1$ 次，$(\frac{p}{p-1})^{k-1}$。

计算贡献之和：$p^{\nu_p(\prod_{i=l}^r s_i)}\times (\frac{p-1}{p})^k\times (\frac{p}{p-1})^{k-1}=p^{\nu_p(\prod_{i=l}^r s_i)}\times \frac{p-1}{p}$。

于是

$$
E(l,r)=\prod_p(p^{\nu_p(\prod_{i=l}^r s_i)}\times \frac{p-1}{p})= \prod_{i=l}^r s_i\times \prod_p \frac{p-1}{p}=\varphi(\prod_{i=l}^r s_i)
$$

证毕！

::::

询问需求 $k^{E(l,r)}\bmod P$ 其中 $P=10^9+7$ 为质数。由费马小定理 $a^m\equiv a^{m\bmod (p-1)}\pmod p$，只需求 $E(l,r)\bmod (P-1)$。

$E(l,r)$ 几乎就是区间乘积，但是对于每个 $s_{l\dots r}$ 中出现的质因子 $p$，还需要乘 $\frac{p-1}{p}$ 的贡献。由于 $P-1$ 是合数还有超小质因子 $2$，不想处理逆元，怎么办？

如果能在某个 $p$ 出现第一次时，不乘 $p$ 而乘 $p-1$ 作为贡献就好了。涉及到区间颜色（这里是出现的质数）的问题，可以想到莫队，这里为了避免逆元不想带删除，顺理成章的使用回滚莫队。

剩下的就是回滚莫队的板子了。但是这样做的复杂度较高，我们需要卡常。

第一个优化是质因数分解。对所有 $s_i$ 分解质因数是不可避免的。如果直接 $O(\sqrt V)$ 分解会超时。可以使用 Pollard-Rho，但很慢。考虑将 $\sqrt{V}$ 内的质数筛出，试除法时就只需遍历 $1\sim \sqrt{V}$ 的质数，由质数密度定理知，这样的时间复杂度为 $O(\frac{n\sqrt V}{\log V}+\sqrt V)$。

然而会被数据里的一堆大质数卡满时间，考虑在试除前进行一次 Miller-Rabin 测试是否为素数，由于值域仅 $10^9$，取前十个质数为基测试即可。

第二个优化是，分解质因数后，合并相同的质因子。回滚莫队中，更新单点需要加入一个 $s_i$ 的所有质因子。优化后，相同的质因子会被一起加入，原来一个 $s_i$ 的质因子可达 $29$ 个，现在至多仅 $9$ 个。

不过这样，更新莫队时需要快速求 $p^k$。注意到这个 $p^k$ 整除 $s_i$，考虑对所有 $s_i$ 的所有不同质因子（至多 $9n$ 个）预处理 $p^k$，满足 $p^k\le V=10^9$。大多数较大的质数 $p$，预处理到 $k=4$ 左右就好了。查询 $p^k$ 变成了 $O(1)$。

记得莫队中存质因子的出现次数用数组，别用哈希表。卡卡就过了。莫队部分的时间复杂度是 $O(n\sqrt n t)$，$t$ 是最大的整数满足 $p_1p_2\dots p_t\le V$，$p_i$ 为质数序列。

以下是 AC 代码，省去了不重要的函数。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 100004
#define mod 1000000007
mt19937 mt(0x66ccff);
ll qpow(ll a,ll b,ll p){ }
namespace Euler_sieve{
    bool p[N];int lp[N],prime[N],cnt,n,q,k;
	void sieve(int n){ }
}
using Euler_sieve::p;
using Euler_sieve::prime;
using Euler_sieve::sieve;
int lst[30]={2,3,5,7,11,13,17,19,23,29};
bool ispr(ll n){ }
vector<ll> fact(ll n){
    if(n==1)return vector<ll>();
    vector<ll> res;res.clear();
    if(ispr(n)){
        res.push_back(n);
        return res;
    }
    for(int i=1;i<=Euler_sieve::cnt&&prime[i]*prime[i]<=n;++i){
        while(n%prime[i]==0)res.push_back(prime[i]),n/=prime[i];
    }
    if(n>1)res.push_back(n);
    return res;
}
int n,q,s[N],st[N],ed[N],bl[N],kk[N],B;
vector<ll> v;vector<pair<int,int> > h[N];
int plst[N*9],plen,prd[N*9][32];ll res[N];
struct query{int l,r,id;};
inline bool cmp(const query&a,const query&b){return a.r<b.r;}
vector<query> qq[N];int cnt[N];long long ans,lstans;
void add(int id,int t){
	int p=plst[id];
    if(cnt[id]==0){ans=ans*(p-1)%(mod-1)*prd[id][t-1]%(mod-1);
    else ans=ans*prd[id][t]%(mod-1);
    cnt[id]+=t;
}
inline int read(){ }
int main(){
    sieve(32000);
    n=read(),q=read();
    for(int i=1;i<=n;++i){
    	v=fact(s[i]=read());
    	sort(v.begin(),v.end());int k=v.size();
    	for(int j=0,c=0;j<k;++j){
    		++c;
    		if(j==k-1||v[j]!=v[j+1])
				h[i].push_back({v[j],c}),c=0,plst[++plen]=v[j];
		}
    }
    sort(plst+1,plst+plen+1);plen=unique(plst+1,plst+plen+1)-plst-1;
    for(int i=1,pt;i<=plen;++i){
    	ll mt=1;pt=1;
    	prd[i][0]=1;
    	while(1){
    		mt*=plst[i];
    		if(mt>1000000000)break;
    		prd[i][pt]=mt;++pt;
		}
	}
    for(int i=1;i<=n;++i){
    	int s=h[i].size();
    	for(int j=0;j<s;++j)h[i][j].first=lower_bound
			(plst+1,plst+plen+1,h[i][j].first)-plst;
	}
    B=sqrt(n);
    for(int c=1,l=1,r=B;l<=n;l+=B,r+=B,++c){
        r=min(r,n);st[c]=l,ed[c]=r;
        for(int i=l;i<=r;++i)bl[i]=c;
    }
    for(int i=1,l,r;i<=q;++i){
        l=read(),r=read(),kk[i]=read();
        if(bl[l]==bl[r]){
            ans=1;
            for(int j=l;j<=r;++j)for(pair<int,int> pr:h[j])add(pr.first,pr.second);
            res[i]=ans;
            for(int j=l;j<=r;++j)for(pair<int,int> pr:h[j])cnt[pr.first]-=pr.second;
        }
        else qq[bl[l]+1].push_back({l,r,i});
    }
    for(int i=2;i<=n&&st[i];++i)sort(qq[i].begin(),qq[i].end(),cmp);
    for(int i=2;i<=n&&st[i];++i){
        int R=st[i]-1;
        ans=1;
        for(int i=1;i<=plen;++i)cnt[i]=0;
        for(query qr:qq[i]){
            while(R<qr.r){
                ++R;
                for(pair<int,int> pr:h[R])add(pr.first,pr.second);
            }
            lstans=ans;
            for(int j=st[i]-1;j>=qr.l;--j){
                for(pair<int,int> pr:h[j])add(pr.first,pr.second);
            }
            res[qr.id]=ans;
            ans=lstans;
            for(int j=st[i]-1;j>=qr.l;--j){
                for(pair<int,int> pr:h[j])cnt[pr.first]-=pr.second;
            }
        }
    }
    for(int i=1;i<=q;++i)printf("%lld\n",qpow(kk[i],res[i],mod));
    return 0;
}
```
