### problem
题目：
初始一个数组，每次询问一个子区间，求将该区间的数分为若干组（不要求组内连续），问每组异或和乘起来最大是多少。  
### solution
解法：有经典结论 $\forall a,b \in \mathbb{N^+},a+b\ge a\oplus b$，还有经典结论$\forall a,b\ge 2,a\times b\ge a+b$，其中 $\oplus$ 是按位异或。  
::::info[为什么 $\forall a,b \in \mathbb{N^+},a+b\ge a\oplus b$]
$a+b=(a\oplus b)+2(a \& b)\ge(a\oplus b)$，其中 $\&$ 是按位与，等号取等当且仅当 $a\oplus b=0$。 
::::
::::info[为什么 $\forall a,b\ge 2,a\times b\ge a+b$]
不失一般性的假设（不妨设） $a\ge b$，有 $a\times b\ge 2b\ge a+b$，等号取等当且仅当 $a=b=2$
::::
合并可以得到 $\forall a,b\ge 2,a\times b> a\oplus b$。  
::::info[为什么合并后没有等号了]
因为不能同时取等qwq。
::::
我们发现若有 $0$ 可以将其分到任意一组有值的位置，这是不会对除 $0$ 外元素产生影响，因此我们可以忽视 $0$。  
::::info[为什么将 $0$ 放在任意元素上没有影响]
$\forall x,0\oplus x=x$
::::
对于 $1$，我们发现单独分组时 $1$ 不会产生贡献，与奇数合并时会让对应元素变得更小，但与偶数合并时会让对应元素变得更大。因此考虑让 $1$ 与尽可能多的偶数合并（若不存在偶数则独立分组，不造成贡献）。  
我们考虑两个偶数谁更应该优先与 $1$ 合并，显然，我们有 $\forall x<y,x(y+1)<(x+1)y$，因此我们应该让较小的偶数先与 $1$ 合并。
::::info[为什么 $\forall x<y,x(y+1)<(x+1)y$]
$x(y+1)=xy+x,(x+1)y=xy+y$，两边同时减去 $xy$ 即证。
::::
考虑如何快速完成后面的事（使较小的若干个偶数获得更多贡献），我们发现这是要求区间内较小的 $k$ 个数的 $f(x)=\frac{x+1}{x}$ 之积。考虑使用主席树维护，相当于主席树上二分。
你直接自信提交，$\color{#e74b3c}\text{WA 55pts}$。  
为啥呢，你赛后突然想到：$\color{red}\Large\text{0没有乘法逆元}$。  
::::info[为什么 $0$ 没有乘法逆元]
**1. 最直观的解释（除法意义）**
乘法逆元的定义是：一个数 $ x $ 的逆元是 $ \frac{1}{x} $，且满足 $ x \times \frac{1}{x} = 1 $。
如果 $ x = 0 $，那么它的逆元就是 $ \frac{1}{0} $。
但小学算术就告诉我们，**“0不能做除数”**。因为除法是乘法的逆运算，如果 $ \forall x,0 \times x = 0 $，你永远无法通过“除以0”得到唯一的那个 $x$，所以这个数不存在。

**2. 核心数学逻辑（乘法规律）**
在常规的实数、有理数或整数系统中，**0乘以任何数都等于0**。
假设 0 有逆元，记作 $ 0^{-1} $。那么根据逆元定义：
$ 0 \times 0^{-1} = 1 $
但是，根据乘法基本性质：
$ 0 \times 0^{-1} = 0 $
这就导出了 $ 0 = 1 $ 的荒谬结论。因为数学体系不允许 0 等于 1（否则整个数系就崩塌了），所以假设不成立，0 没有乘法逆元。

**3. 抽象代数视角（运算规则）**
我们平时用的数（实数）在数学上叫“域”。域有一条关键公理：**非零元素才有乘法逆元**。
为什么把0排除在外？因为整个域的结构依赖于加法和乘法的分配律。如果把0的逆元强行加进去，分配律会被破坏，导致所有数都变成0，这个系统就没用了。所以，**“0没有逆元”不是巧合，而是为了保证整个运算系统有意义而设定的必然规则**。  
> 注:以上文本由 AI 生成，因为我编不下去了。
::::
于是你特判了出现 $998244353$ 和 $\frac{998244353}{998244352}$ 的地方，改为统计个数，然后发现过了。  
时间，空间复杂度均为 $O(n\log V)$。  
哦对了，你主席树上先别急着求逆元，维护分子和分母来算，不然就是双 log 的了。
### Code
代码好丑qwq。
```
#include<bits/stdc++.h>
#define ll long long
#define f first
#define s second
using namespace std;
#define mod 998244353
ll fp(ll a,ll b,int p=mod){
	ll ans=1,base=a;
	while(b){
		if(b&1) (ans*=base)%=p;
		(base*=base)%=p;
		b>>=1;
	}
	return ans;
}
inline ll read() {
	ll x=0;
	short f=1;
	char c=getchar();
	while(c>57||c<48) {
		if(c==45) f=-1;
		else f=1;
		c=getchar();
	}
	while(c<58&&c>47) {
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
inline void write(ll x) {
	if(x<0ll) putchar(45),x=~x+1;
	if(x>9ll) write(x/10);
	putchar(x%10|48);
}
int n=read(),q=read();
ll pre[500005],ipre[500005];
int a[500005],c[500005],C[500005];
ll s[500005];
int RT[500005];
struct node{
	int sum=1,ls,rs,cnt,v0;
}N[15000005];
int I;
int insert(int x,int p,int l,int r){
	int id=++I;
	N[id]=N[x];
	N[id].cnt++;
	if(p==mod>>1)N[id].v0++;
	if(l==r){
		if(p!=mod>>1)N[id].sum=(ll)N[id].sum*(1+fp(p<<1,mod-2))%mod;
		return id;
	}
	if(p<=l+r>>1)N[id].ls=insert(N[id].ls,p,l,l+r>>1);
	else N[id].rs=insert(N[id].rs,p,(l+r>>1)+1,r);
	N[id].sum=(ll)N[N[id].ls].sum*N[N[id].rs].sum%mod;
	return id;
}
pair<ll,ll> query(int L,int R,int l,int r,int&c){
	if(N[R].cnt-N[L].cnt==0)return {1,1};
	if(N[R].cnt-N[L].cnt<=c){
		c-=N[R].cnt-N[L].cnt;
		return N[L].v0^N[R].v0?pair<ll,ll>(1,0):pair<ll,ll>(N[L].sum,N[R].sum);
	}
	if(l==r){
		pair<ll,ll>res(fp(l<<1,c),fp(l<<1|1,c));
		c=0;
		return res;
	}
	int mid=l+r>>1;
	pair<ll,ll>res=query(N[L].ls,N[R].ls,l,mid,c);
	if(!c)return res;
	pair<ll,ll>t=query(N[L].rs,N[R].rs,mid+1,r,c);
	return {res.f*t.f%mod,res.s*t.s%mod};
}
signed main(){
	for(int i=1;i<=n;i++)a[i]=read(),c[i]=c[i-1]+(a[i]==1),s[i]=s[i-1]+a[i],C[i]=C[i-1]+(a[i]==998244353);
	pre[0]=1;
	for(int i=1;i<=n;i++)pre[i]=a[i]>=2&&a[i]!=998244353?pre[i-1]*a[i]%mod:pre[i-1];
	ipre[n]=fp(pre[n],mod-2);
	for(int i=n;i;i--)ipre[i-1]=a[i]>=2&&a[i]!=998244353?ipre[i]*a[i]%mod:ipre[i];
	for(int i=1;i<=n;i++)if(a[i]&&!(a[i]&1))RT[i]=insert(RT[i-1],a[i]>>1,1,~(-1<<29));else RT[i]=RT[i-1];
	while(q--){
		int l=read(),r=read(),c1=c[r]-c[l-1],v=pre[r]*ipre[l-1]%mod;
		if(s[r]==s[l-1]||C[r]^C[l-1])putchar(48);
		else if(!c1)write(v);
		else{
			pair<ll,ll> q=query(RT[l-1],RT[r],1,~(-1<<29),c1);
			write(((ll)v*q.s%mod*fp(q.f,mod-2)%mod+mod)%mod);
		}
		putchar(10);
	}
}
```
