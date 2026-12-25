转自[这里](https://www.luogu.com.cn/article/d59g2z65)。对此题有针对化修改。

# 前言

本题目为许多小板子的集合体，请先完成以下模板题再阅读此文章（不过您既然点进紫题那您应当也已经会了）：

- [P1226 【模板】快速幂](https://www.luogu.com.cn/problem/P1226)；
- [P1495 【模板】CRT](https://www.luogu.com.cn/problem/P1495)；
- [P3846 【模板】BSGS](https://www.luogu.com.cn/problem/P3846)；
- [P6091 【模板】原根](https://www.luogu.com.cn/problem/P6091)；
- [P5656 【模板】exgcd](https://www.luogu.com.cn/problem/P5656)；


老样子，请时刻拿笔演算，仔细研读以确保理解。

本人为蒟蒻，文笔一坨，不可接受请移步其他题解。

祝好运。

# 符号约定


- 在本文中，无特殊说明，所有数均为整数，所有指数均不小于 $0$；
- 在本文中，记模 $m$ 意义下 $a$ 的阶为 $\delta_m(a)$；
- 在本文中，无特殊说明，$p$ 均为素数，$\mathbb{P}$ 为正质数集，且 $1\not\in\mathbb{P}$。
# 前置知识

## 剩余系内多项式同余方程的性质

假设 $\operatorname{f}(x)=\sum_{i=0}^na_ix^i$ 为多项式函数，$m_1\perp m_2$，则 $f(x)\equiv 0\pmod{m_1m_2}\Leftrightarrow\begin{cases}\operatorname{f}(x)\equiv0\pmod {m_1}\\\operatorname{f}(x)\equiv0\pmod{m_2}\end{cases}$

由于证明过于显然，留作习题（提示：整除性质和 CRT）。

## 关于原根、阶的常识


- 若 $a^{k}\equiv 1 \pmod m$，则有 $\delta_m(a)\mid k$；
- 若 $0\le k<\delta_m(a)$，则有 $a^k\not\equiv1\pmod m$；
- 若 $0\le i,j<\delta_m(a),i\ne j$，则有 $a^j\not\equiv a^i\pmod m$；
- 若 $m=2,4,p^k,2p^k$，其中 $p$ 为奇素数，$k>0$，则模 $m$ 意义下必有原根；
- 若 $m\ne 2,4,p^k,2p^k$，其中 $p$ 为奇素数，$k>0$，则模 $m$ 意义下必无原根；
- 若 $g$ 为模 $m$ 意义下原根，则 $g^k\equiv g^t\pmod m\Leftrightarrow k\equiv t \pmod {\varphi(m)}$。


若有不解，请回去看“前言”中模版题的题解。

# 题意

解同余方程（注意部分字母与原题不同）：

$$x^n\equiv a\pmod m,x\in [0,m-1],2\nmid m$$

在此我们先特判掉 $m=1$ 的特殊情况，其解为 $x\equiv 0\pmod 1$。

# 解

无需多言，套路地使用 CRT 将方程转化为

$$\begin{cases}x^n&\equiv a\pmod {p_1^{k_1}}\\x^n&\equiv a\pmod {p_2^{k_2}}\\\cdots\\x^n&\equiv a\pmod {p_w^{k_w}}\end{cases}$$

其中，有 $p_i\in\mathbb{P},\prod_{i=1}^wp_i^{k_i}=m$。

:::info[为什么上述转化等效]
~~留作习题答案略~~

见上文对**剩余系内多项式同余方程的性质**的讨论。
:::

现在我们只需要关注单个方程 $x^n\equiv k\pmod{p_i^{k_1}}$，在后文我们将直接记作 $x^n\equiv a\pmod{p^k}$。

至于解完之后如何合并，自然是使用 DFS 枚举各个方程所有的解，然后使用 CRT 合并。

先让我们考虑一些情况。

## 情况 1

当 $a\equiv 0\pmod{p^k}$ 时，原式等价于 $x^n\equiv0\pmod{p^k}$。

设 $x=bp^t,p\nmid b$，代入得  
$$b^np^{tn}\equiv0\pmod{p^k}$$

即

$$p^k\mid b^np^{tn}$$

所以有 $tn\ge k$，即 $t\ge \left \lceil \dfrac{k}{n} \right \rceil $。

那么改写 $x=vp^{\lceil \frac{k}{n} \rceil}$，则有

$$x^n\equiv v^np^{{\lceil \frac{k}{n} \rceil}n}\equiv0\pmod{p^k}$$

由此我们便得到了此时的通解

$$x\equiv vp^{\lceil \frac{k}{n} \rceil}\pmod{p^k}$$

## 情况 2

我们有 $p\mid a,a\not\equiv 0\pmod{p^k}$。

我们改写 $a=bp^d,p\nmid b$ 和 $x=cp^z,p\nmid c$。显然有 $d<k$。

可得 $c^np^{zn}\equiv bp^d\pmod {p^k}$，即 $\exists q\in\mathbb{Z},c^np^{zn}+qp^k=bp^d$。显然有 $zn<k$。

由裴蜀定理，$\gcd(p^{zn},p^k)\mid bp^d$，由 $zn<k$ 可得前式等效于 $zn\le d$。

同理，同余式亦可变形为 $\exists q\in\mathbb{Z},bp^d+qp^k=c^np^{zn}$。由裴蜀定理，$\gcd(p^d,p^k)\mid c^np^{zn}$，由 $d<k$ 可知前式等效于 $d\le zn$。

综上可得，$zn=d$。

那么，原式等效于 $c^np^d\equiv bp^d\pmod {p^k}$。由同余式的性质知原式等价于 $c^n\equiv b\pmod {p^{k-d}}$。

假设我们得到了上式的一个解 $c\equiv c_0\pmod{p^{k-d}}$，可以得到原式等效于 $((yp^{k-d}+c_0)p^z)^n\equiv b\pmod{p^k},y\in\mathbb{Z}$，即 $(yp^{k-d+z}+c_0p^z)^n\equiv b\pmod{p^k}$，即原方程的解为 $c\equiv yp^{k-d+z}+c_0p^z\pmod{p^k}$。

至此我们将原问题规约到了 $p\nmid a$ 的情况上。

## 情况 3

我们有 $p\nmid a$。

我们先证明一下一定有 $p\nmid x$。

使用反证法：假设有 $p\mid x$，则令 $x=bp^r,p \nmid b$，代入得 $b^np^{rn}\equiv a\pmod {p^k}$，即 $\exists q \in \mathbb{Z},b^np^{rn}+qp^k=a$，由假设与裴蜀定理，有 $p\mid \gcd(p^{rn},p^k)\mid a$，与 $p\nmid a$ 矛盾。故一定有 $p\nmid x$。

由此可知，方程的解一定与模数互质，由此可以使用离散对数或指标组解决。

由于模数为奇数，一定有 $p\ne 2$ ，故可以找到模 $p^k$ 剩余系的原根 $g$。对 $a$ 求离散对数，使 $a\equiv g^t\pmod {p^k}$。再令 $x\equiv g^u\pmod{p^k}$，可将原方程变形为

$$g^{un}\equiv g^t\pmod{p^k}$$

$$un\equiv t\pmod{\varphi(p^k)}$$

解二元一次不定方程后代入即可。


由此，解法结束。

# 时间复杂度

时间复杂度为 $O(\sqrt{m}+g\log^2 m+\sum_p\sqrt{p})$，分别表示质因数分解，CRT 和每一个模数的计算，其中 $g$ 为解的总数。足以通过本题。

# 代码实现

建议封装一下解一次同余方程的解。

```cpp
#include <cstdio>
#include <algorithm>
#include <unordered_map>
#include <random>
#include <ctime>
using namespace std;
typedef long long ll;
mt19937_64 rd(time(nullptr));
struct pjsk
{
	ll x0,d,m;
	bool flag;
	pjsk(ll ix0=0,ll id=1,ll im=1)
	{
		flag=1;
		x0=ix0;
		d=id;
		m=im;
	}
	pjsk(const char* t)
	{
		flag=0;
	}
	void operator>>(vector<ll>& v) const
	{
		if(!flag)return ;
		ll x=x0;
		v.push_back(x);
		x=(x+d)%m;
		for(;x!=x0;x=(x+d)%m)
		{
			v.push_back(x);
		}
	}
};
pair<ll,ll> exgcd(ll a,ll b)
{
	if(b==0)
	{
		return make_pair(1ll,0ll);
	}
	pair<ll,ll> r=exgcd(b,a%b);
	return make_pair(r.second,r.first-a/b*r.second);
}
ll gcd(ll a,ll b)
{
	if(!b)return a;
	return gcd(b,a%b);
}
pjsk LimboCompany(ll a,ll b,ll m)
{
	ll mzk5=gcd(a,m);
	if(b%mzk5)
	{
		return pjsk("Nightcord at 25:00\n");
	}
	ll ena5=(exgcd(a,m).first%m+m)%m*(b/mzk5)%m;
	return pjsk(ena5,m/mzk5,m);
}
ll ksm(ll a,ll b,ll m)
{
	ll r=1ll;
	while(b)
	{
		if(b&1)
		{
			r=r*a%m;
		}
		a=a*a%m;
		b>>=1;
	}
	return r;
}
ll inv(ll a,ll b)
{
	return (exgcd(a,b).first%b+b)%b;
}
void cutI(ll x,vector<pair<ll,int> >& v)
{
	v.clear();
	ll tomori=x;
	for(ll i=2;i*i<=tomori;++i)
	{
		if(x%i==0)
		{
			int cnt=0;
			while(x%i==0)
			{
				x/=i;
				++cnt;
			}
			v.push_back(make_pair(i,cnt));
		}
	}
	if(x>1)
	{
		v.push_back(make_pair(x,1));
	}
}
namespace G
{
	vector<pair<ll,int> > vc;
	ll getg(ll p,ll k)
	{
		if(p==2ll)return 1ll;
		ll phim=(p-1)*ksm(p,k-1,1e17);
		cutI(phim,vc);
		ll m=ksm(p,k,1e17);
		while(1)
		{
			ll g=rd()%m;
			if(ksm(g,phim,m)!=1)
			{
				continue;
			}
			bool flag=1;
			for(pair<ll,int> pz:vc)
			{
				ll d=(phim)/pz.first;
				if(ksm(g,d,m)==1)
				{
					flag=0;
					break;
				}
			}
			if(flag)
			{
				return g;
			}
		}
	}
}
namespace BSGSt
{
	unordered_map<ll,ll> mp;
	ll BSGS(ll g,ll a,ll p)
	{
		a%=p;
		if(!a)
		{
			return 1e18;
		}
		mp=unordered_map<ll,ll>();
		ll B=sqrt(p);
		ll t=ksm(inv(g,p),B,p);
		ll w=1ll;
		for(ll i=0;i<p-1;i+=B)
		{
			mp[a*w%p]=i;
			w=w*t%p;
		}
		w=1ll;
		ll knd=1e18;
		for(ll j=0;j<B;++j)
		{
			if(mp.count(w))
			{
				knd=min(knd,mp[w]+j);
			}
			w=w*g%p;
		}
		return knd;
	}
	
}
using BSGSt::BSGS;
using G::getg;
namespace SOLVEII
{
	void solve0(ll n,ll p,ll k,vector<ll>& ans)
	{
		ll z=(k+n-1)/n;
		ll ffd=ksm(p,z,1e17);
//		ll tfd=ksm(p,k-z,1e17);
		pjsk soyo(0,ffd,ksm(p,k,1e17));
		soyo>>ans;
	}
	void solveIII(ll n,ll a,pair<ll,ll> prm,vector<ll>& ans)
	{
		ll m=ksm(prm.first,prm.second,1e17);
		ll p=prm.first;
		ll k=prm.second;
		ll g=getg(p,k);
		ll t=BSGS(g,a,m);
		ll phim=ksm(p,k-1,1e17)*(p-1);
		pjsk mhy=LimboCompany(n,t,phim);
		mhy>>ans;
		for(ll& t:ans)
		{
			t=ksm(g,t,m);
		}
	}
	vector<ll> fans;
	void solveII(ll n,ll a,pair<ll,ll> prm,vector<ll>& ans)
	{
		
		ans.clear();
		ll m=ksm(prm.first,prm.second,1e17);
		ll p=prm.first;
		ll k=prm.second;		
		a%=m;
		if(a==0)
		{
			solve0(n,p,k,ans);
			return ;
		}
		if(a%p==0)
		{
			ll d=0ll;
			while(a%p==0)
			{
				a/=p;
				++d;
			}
			if(d%n!=0)return ;
			ll z=d/n;
			solveIII(n,a,make_pair(p,k-d),ans);
			ll anon=ksm(p,z,1e17);
			fans.clear();
			for(ll t:ans)
			{
				fans.push_back(t*anon%m);
			}
			
			ll rana=ksm(p,k-d+z,1e17);
			ans.clear();
			for(ll t:fans)
			{
				pjsk taki(t,rana,m);
				taki>>ans;
			}
			return ;
		}
		solveIII(n,a,prm,ans);
	}
}
int T;
ll n,m,k;
vector<pair<ll,int> > fvc;
vector<ll> ans[50];
vector<ll> tans;
void dfs(int id,ll na,ll op)
{
	if(id>=(int)fvc.size())
	{
		tans.push_back(na);
		return ;
	}
	ll pff=ksm(fvc[id].first,fvc[id].second,(ll)1e17);
	for(ll t:ans[id])
	{
		dfs(id+1,(pff*inv(pff,op)%(pff*op)*na%(pff*op)+op*inv(op,pff)%(pff*op)*t%(pff*op))%(pff*op),pff*op);//CRT
	}
}
int main()
{
	scanf("%d",&T);
	while(T--)
	{
		scanf("%lld%lld%lld",&n,&k,&m);
        m=m*2+1;
		if(m==1)
		{
			printf("1\n0\n");
			continue;
		}
		cutI(m,fvc);
		tans.clear();
		bool flag=1;
		for(int i=0;i<(int)fvc.size();++i)
		{
			SOLVEII::solveII(n,k,fvc[i],ans[i]);
			if(ans[i].size()==0)
			{
				flag=0;
				break;
			}
		}
		if(!flag)
		{
			printf("0\n");//无解时及时跳出，否则可能会被卡
			continue;
		}
		dfs(0,0,1);
		printf("%d\n",(int)tans.size());
	}
	return 0;
}


```
~~对了，代码中藏了一些小巧思，可以找一找~~。
# 参考资料

- 《初等数论》，潘承洞、潘承彪著，北京大学出版社，2003 年出版。
