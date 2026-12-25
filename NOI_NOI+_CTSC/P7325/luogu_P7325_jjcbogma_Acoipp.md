先把 $a=0,b=0$ 判断了。

如果 $F_1=a,F_2=b$，那么可以证明设 $f$ 是 $f_1=1,f_2=1$ 生成的斐波那契数列，那么 $F_i = f_{i-2}a+f_{i-1}b$。

于是要找到一个最小的 $i$ 满足 $f_{i-2}a+f_{i-1}b \equiv 0 \pmod m$ 即可，但是有定理“皮萨诺周期”告诉我们 $(f_{i-2},f_{i-1})$ 是有周期的，并且不超过 $O(6m)$，于是我们可以预处理出来所有可能的 $f$ 点对，就可以实现 $O(nm)$ 的算法了。

考虑优化，设 $f_{i-2}$ 为 $x$，$f_{i-1}$ 为 $y$，那么问题等价于快速找到 $ax+by \equiv 0 \pmod m$ 的 $(x,y)$，首先移项得 $ax \equiv -by \pmod m$，然后有 $\frac ab \equiv - \frac yx \pmod m$，如果 $m$ 是质数的话，直接存下所有 $-\frac yx$，然后查询 $\frac ab$ 即可。

这样做的前提是 $\gcd(b,m)=\gcd(x,m)=1$，回到原问题 $ax \equiv -by \pmod m$，令 $b \gets -b$，则 $ax \equiv by \pmod m$。

首先，考虑设 $t=\gcd(a,b,m)$，那么有 $a'\gets \frac at,b' \gets \frac bt,m' \gets \frac mt$，有 $a'x \equiv b'y \pmod  m'$，这时，$\gcd(b',m')$ 和 $\gcd(x,m')$ 仍然可能不为 $1$。

但是根据 Fib 数列的性质 $\gcd(x,y)=1$，再根据同余相关结论，有 $\gcd(a',m')=\gcd(y,m')=p$，$\gcd(b',m')=\gcd(x,m')=q$，于是，得到 $\frac{a'x}{pq} \equiv \frac {b'y}{pq} \pmod {\frac{m'}{pq}}$，形式化一下可以写成 $a''x'' \equiv b''y'' \pmod m''$，根据上述结论 $\gcd(b'',m'')=\gcd(x'',m'')=1$，于是就可以求逆元了。

最后，对于所有可能的 $m',x,y$，存若干个二元组 $(p,q,inv,m')$ 即可，最后查询的时候可以直接计算出 $m',p,q,inv$，就可以解决此问题了。（$inf$ 是上文中的逆元的值）

如果把哈希表和最大公因数看作 $O(1)$ 那么时间复杂度为 $O(f(m)+n)$（$f(m)$ 为 $m$ 的约数之和）。

代码如下，仅供参考：

```cpp
#include<bits/stdc++.h>
#define ll int
#define N 700005
using namespace std;
struct node{ll a,b,c,d;};
bool operator == (const node& a,const node& b){return a.a==b.a&&a.b==b.b&&a.c==b.c&&a.d==b.d;}
struct hsh_table{
	node val[2000005];
	ll val2[2000005],ne[2000005],head[2000005],tot=0;
	void insert(node x,ll y){
		ll p = (1ll*x.a*131+1ll*x.b*13331+1ll*x.c*1333331)%1999997;
		tot++;
		ne[tot] = head[p],head[p] = tot,val[tot] = x,val2[tot] = y;
	}	
	ll found(node x){
		ll p = (1ll*x.a*131+1ll*x.b*13331+1ll*x.c*1333331)%1999997,ans = INT_MAX;
		for(ll i=head[p];i;i=ne[i]) if(val[i]==x) ans=min(ans,val2[i]);
		return ans;
	}
}op;
ll n,m,a,b,i,j,temp,m_;
ll exgcd(ll a,ll b,ll &x,ll &y){
	if(b==0){
		x=1,y=0;
		return a;
	}
	ll temp = exgcd(b,a%b,x,y);
	ll z = x;
	x = y,y = z-y*(a/b);
	return temp;
}
ll solve(ll a,ll b,ll c){
	ll x,y;
	ll d = exgcd(a,b,x,y);
	if(c%d!=0) return -1;
	ll x0 = x*(1/d),y0 = y*(1/d);
	x0 = (x0%(b/d)+b/d)%b/d;
	return x0;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(i=2;i<=m;i++){
		if(m%i==0){
			ll x=1,y=0;
			for(j=0;;j++){
				if(x&&y){
					ll p = __gcd(x,i),q = __gcd(y,i),m_ = i/p/q,las = 1ll*(y/q)*solve(x/p,m_,1)%m_;
					op.insert((node){p,q,las,i},j);
				}
				x=(x+y)%i,swap(x,y);
				if(x==1&&y==0) break;
			}
		}
	}
	while(n--){
		cin>>a>>b,a%=m,b%=m,b=(m-b)%m,temp=__gcd(a,__gcd(b,m)),a/=temp,b/=temp,m_=m/temp;
		if(a==0){
			cout<<0<<endl;
			continue;
		}
		if(b==0){
			cout<<1<<endl;
			continue;
		}
		ll p = __gcd(a,m_),q = __gcd(b,m_),m__ = m_/p/q;
		a /= p,b /= q;
		ll ans = op.found((node){q,p,1ll*a*solve(b,m__,1)%m__,m_});
		if(ans<=1e9) cout<<ans<<endl;
		else cout<<-1<<endl;
	}
	return 0;
}
```
