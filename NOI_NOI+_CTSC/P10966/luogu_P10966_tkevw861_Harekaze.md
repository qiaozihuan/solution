简单设出 $f_i$ 表示前 $i$ 个数的最小成本，钦定一段全部变成 $a_j$，转移 $f_i=\min_{0\leq j\leq i-k}\{f_j+s_i-s_j-(i-j)\times a_{j+1}\}$。

显然是一个斜率优化形式，注意一下 $i-k$ 加入时机就做完了，复杂度 $O(n)$。

::::success[斜率优化]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 i128;
const ll N=5e5+5,INF=1e18;
ll a[N],s[N],q[N],f[N];
inline ll X(ll x){return a[x+1];}
inline ll Y(ll x){return f[x]+x*a[x+1]-s[x];}
int main()
{
	ll T;
	scanf("%lld",&T);
	while(T--)
	{
		ll n,k;
		scanf("%lld%lld",&n,&k);
		for(ll i=1;i<k;i++)f[i]=INF;
		for(ll i=1;i<=n;i++)scanf("%lld",&a[i]),s[i]=s[i-1]+a[i];
		ll hh=1,tt=0;
		for(ll i=k;i<=n;i++)
		{
			while(hh<tt&&(i128)(Y(q[tt])-Y(q[tt-1]))*(X(i-k)-X(q[tt]))>=(i128)(Y(i-k)-Y(q[tt]))*(X(q[tt])-X(q[tt-1])))tt--;
			q[++tt]=i-k;
			while(hh<tt&&(i128)(Y(q[hh+1])-Y(q[hh]))<=(i128)(X(q[hh+1])-X(q[hh]))*i)hh++;
			ll j=q[hh];
			f[i]=f[j]+s[i]-s[j]-(i-j)*a[j+1];
		}
		printf("%lld\n",f[n]);
	}
	return 0;
}
```
::::

当然这个式子是有决策单调性的。设 $w(j,i)=s_i-s_j-(i-j)\times a_{j+1}$，显然有：

$$\Delta_i w(j,i)=w(j,i+1)-w(j,i)=a_i-a_{j+1}$$

$$\Delta_j(\Delta_i w(j,i))=\Delta_i w(j+1,i)-\Delta_i w(j,i)=a_{j+1}-a_{j+2}\leq 0$$

因为 $w$ 的二阶混差非正，因此问题 $f_i$ 具有决策单调性，使用二分队列或简易 LARSCH 可优化到 $O(n\log n)$。

::::success[决策单调性]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=5e5+5,INF=1e18;
ll n,k,a[N],s[N],f[N],opt[N];
void check(ll j,ll i)
{
	if(j>i-k)return;
	ll w=s[i]-s[j]-a[j+1]*(i-j);
	if(f[i]>f[j]+w)f[i]=f[j]+w,opt[i]=j;
}
void solve(ll l,ll r)
{
	ll i=(l+r+1)>>1;
	for(ll j=opt[l];j<=opt[r];j++)check(j,i);
	if(r>i)solve(l,i);
	for(ll j=l+1;j<=i;j++)check(j,r);
	if(l<i)solve(i,r);
}
int main()
{
	ll T;
	scanf("%lld",&T);
	while(T--)
	{
		scanf("%lld%lld",&n,&k);
		for(ll i=1;i<=n;i++)scanf("%lld",&a[i]),s[i]=s[i-1]+a[i];
		for(ll i=1;i<=n;i++)f[i]=INF,check(0,i);
		solve(0,n),printf("%lld\n",f[n]);
	} 
	return 0;
}
```

::::
