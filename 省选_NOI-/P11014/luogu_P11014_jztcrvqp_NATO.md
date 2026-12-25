#### ~~锐评：~~

~~纯纯的唐题，感觉不是很有素质。~~

### 思路浅析：

观察到题目中的柿子，一个和 $j$ 有关的数除以一个和 $i,j$ 都有关的数，下面除掉一个和 $i,j$ 都有关的数是不好优化的，因此我们重点考虑 $a(\operatorname{lcm}(w_i,w_j))+a(\gcd(w_i,w_j))$ 这一坨是否能够拆成两个独立的、只和 $w_i$ 或 $w_j$ 有关的两个数的和。

$\operatorname{lcm},\gcd$ 两个函数的同时出现令我们警觉，考虑 $a(\operatorname{lcm}(w_i,w_j)),a(\gcd(w_i,w_j))$ 分别在干什么。

$a(\operatorname{lcm}(w_i,w_j))$ 计算了所有只在 $w_i$ 或 $w_j$ 中出现了的质因数的和 $1$ 次和同时在 $w_i$ 和 $w_j$ 都出现的质因数的和 $1$ 次；$a(\gcd(w_i,w_j))$ 计算了同时在 $w_i$ 和 $w_j$ 都出现的质因数的和 $1$ 次。

回过头来一看，这 TM 不就是 $w_i$ 所有质因数的和加上 $w_j$ 所有质因数的和吗！！！

我们就得到了 $a(\operatorname{lcm}(w_i,w_j))+a(\gcd(w_i,w_j))=a(w_i)+a(w_j)$。

剩下就可以乱做了，由于除掉一个和是不好做的，考虑改为取个倒数后取 $\min$（奇怪的是本人是被上面的 $a(\operatorname{lcm}(w_i,w_j))+a(\gcd(w_i,w_j))=a(w_i)+a(w_j)$ 骗了半年，取倒感觉就是很自然的想法），那么现在柿子是这样的：

$$m_i=\frac{1}{\min\limits_{j=1}^{i-1}\frac{a(w_j)+a(w_i)}{m_j}}+k$$

显然 $\min\limits_{j=1}^{i-1}\frac{a(w_j)+a(w_i)}{m_j}$ 是典型的斜率优化 $kx+b$ 的形式，令 $k=\frac{1}{m_j},b=\frac{a(w_j)}{m_j}$ 套上斜率优化即可。

#### 参考代码：

赛时因为几个神秘 $\le,<$ WA 了半天，乱改改就过了，为了偷懒直接拉了个李超树板子，时间复杂度 $n\log n$。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define un unsigned
#define db long double
using namespace std;
const db eps=0;
ll n,k;
double m[182377];
bool vis[182377];
ll zs[182377],cnt,mz[182377],w[182377];
void init()
{
	for(ll i=2;i<=182376;++i)
	{
		if(!vis[i])zs[++cnt]=i,mz[i]=i;
		for(ll j=1;j<=cnt&&zs[j]*i<=182376;++j)
		{
			vis[zs[j]*i]=1;
			mz[zs[j]*i]=zs[j];
			if(i%zs[j]==0)break;
		}
	}
}
ll get_a(ll s)
{
	ll cot=0;
	while(s!=1)
	{
		cot+=mz[s];
		ll now=mz[s];
		while(s%now==0)s/=now;
	}
	return cot;
}
#define MAXN 182376
struct tree
{
	ll l,r;
	db k,b;
}tr[729505];
void build(ll id,ll l,ll r)
{
	tr[id].l=l;tr[id].r=r;
	tr[id].b=214748364719260817ll;
	if(l==r)return;
	ll mid=l+r>>1;
	build(id*2,l,mid);
	build(id*2+1,mid+1,r);
}
db js(ll x,db k,db b)
{
	return (db)(x*1.00)*k+b;
}
struct px
{
	db y;
	px()
	{
	y=214748364719260817ll;
	}
};
px min(px a,px b)
{
	if(a.y+eps<=b.y-eps)return a;
	return b;
}
void pushdown(ll id,db k,db b)
{
	db yk=tr[id].k,yb=tr[id].b;
	ll mid=tr[id].l+tr[id].r>>1;
	db yl=js(tr[id].l,yk,yb),ymid=js(mid,yk,yb),yr=js(tr[id].r,yk,yb);
	db nl=js(tr[id].l,k,b),nmid=js(mid,k,b),nr=js(tr[id].r,k,b);
	if(nl-eps>yl+eps&&nr-eps>yr+eps)return;
	if(nl+eps<=yl-eps&&nr+eps<=yr-eps)
	{
		tr[id].k=k;tr[id].b=b;
		return;
	}
	if(nmid+eps<=ymid-eps)swap(tr[id].k,k),swap(tr[id].b,b),swap(yl,nl),swap(yr,nr);
	if(nl+eps<=yl-eps)
	pushdown(id*2,k,b);
	if(nr+eps<=yr-eps)
	pushdown(id*2+1,k,b); 
}
px query(ll id,ll ml)
{
	if(tr[id].l==tr[id].r)
	{
		px kkk;
		kkk.y=js(ml,tr[id].k,tr[id].b);
		return kkk;
	}
	px ans;
	ans.y=js(ml,tr[id].k,tr[id].b);
	if(ml<=tr[id*2].r)ans=min(ans,query(id*2,ml));
	else ans=min(ans,query(id*2+1,ml));
	return ans;
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	init();build(1,1,MAXN);
	cin>>n>>m[1]>>k;
	for(ll i=1;i<=n;++i)cin>>w[i];
	pushdown(1,1.00/m[1],get_a(w[1])*1.00/(1.00*m[1]));
	for(ll i=2;i<=n;++i)
	{
		ll p=get_a(w[i]);
		m[i]=k+(1.00/query(1,p).y);
		pushdown(1,1.00/(m[i]*1.00),p*1.00/(1.00*m[i]));
	}
	db res=0;
	for(ll i=1;i<=n;++i)res+=m[i];
	cout<<fixed<<setprecision(10)<<res;
}
```
