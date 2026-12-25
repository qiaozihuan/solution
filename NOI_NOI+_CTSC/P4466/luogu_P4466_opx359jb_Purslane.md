# Solution

尝试给 $a+b \mid ab$ 提供一个通解。显然 $a + b \mid a^2+ab$，所以 $a+b \mid a^2$，同理 $a+b \mid b^2$，所以 $a+b \mid \gcd(a,b)^2$。

令 $d=\gcd(a,b)$，$A=\dfrac{a}{d}$，$B = \dfrac{b}{d}$，则 $A+B \mid d$。

设 $d=k(A+B)$，所以 $a+b=k(A+B)^2$，$ab=ABk^2(A+B)^2$ 显然满足。

因此答案就是：
$$
\sum_{i=1}^n \sum_{j=i+1}^n [\gcd(i,j)=1] \lfloor \dfrac{n}{j(i+j)} \rfloor
$$
套路性莫比乌斯反演，得到：
$$
\sum_{d=1}^n \mu(d) \sum_{i=1}^{\lfloor \frac{n}{d} \rfloor} \sum_{j=i+1}^{\lfloor \frac{n}{d} \rfloor} \lfloor \frac{n}{d^2j(i+j)} \rfloor
$$

注意到 $d < \sqrt n$，所以可以直接暴力求。现在考虑

$$
\sum_{i=1}^{n} \sum_{j=i+1}^n \lfloor \dfrac{m}{j(i+j)} \rfloor
$$
如何求。

实际上要满足 $j^2 \le m$，即 $j \le \sqrt m$，所以求和上下界都会缩小很多。

枚举 $j$，发现每次只需要求 $f(\lfloor \dfrac{m}{j} \rfloor,j+1,2j-1)$，其中 $f(k,l,r) = \sum_{i=l}^r \lfloor \dfrac{k}{i} \rfloor$。当 $j$ 小的时候可以 $O(j)$ 暴力枚举， $j$ 大的时候可以 $O(\sqrt \frac{m}{j})$ 整除分块。

这样做似乎有点暴力，但是很容易发现单独计算一次和式复杂度为 $O(m^{0.75})$，所以总的复杂度为 $O(n^{0.75})$，其实非常简单。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,m=1000000,flg[MAXN],mu[MAXN];
ll ans;
void init(int mx) {
	mu[1]=1;
	vector<int> pr;
	ffor(i,2,mx) {
		if(!flg[i]) pr.push_back(i),mu[i]=-1;
		for(auto v:pr) {
			if(i*v>mx) break ;
			flg[i*v]=1;
			if(i%v==0) break ;
			mu[i*v]=-mu[i];	
		}
	}
	return ;
}
map<int,ll> mp;
ll f(int m,int l,int r) {
    if(r>m) r=m;
	if(r-l<=5000) {
		ll ans=0;
		ffor(i,l,r) ans+=m/i;
		return ans;
	}
	int L=l;
	ll ans=0;
	while(L<=m) {
		int R=m/(m/L),llx=max(L,l),rrx=min(R,r);
		if(llx<=rrx) ans+=(m/L)*(rrx-llx+1);
		L=R+1;
	}
	return ans;
}
ll solve(int m) {
	if(mp.count(m)) return mp[m];
	int u=sqrt(m);
	ll ans=0;
	ffor(i,1,u) ans+=f(m/i,i+1,2*i-1);
	return ans;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	init(1000000);
	cin>>n;
	ffor(d,1,n/d) ans+=mu[d]*solve(n/d/d);	
	cout<<ans;
	return 0;
}
```
