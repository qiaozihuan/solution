CF868F 和 CF617E 二合一题。

容易写出 $f_{i,k}=\min\{f_{j,k-1}+w(j+1,i)\}$，至于 $w(j+1,i)$ 的计算可参考 CF617E，一样的实现方法，也就是对 $a_i$ 做一个前缀异或和，然后莫队计数。

然后是很典型的二维矩阵上的合法点对，$w$ 满足四边形不等式。

然后就可以决策单调性分治优化，莫队指针均摊下来总的复杂度就是 $O(nk\log n)$ 的。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+5,M=(1<<20)+5;
ll n,m,d,l,r,sum,a[N],s[N],cnt[M],f[N][21];
inline void add(ll x){sum+=cnt[x^d],cnt[x]++;}
inline void del(ll x){cnt[x]--,sum-=cnt[x^d];}
inline void move(ll L,ll R)
{
	while(l>L)add(s[--l]);
	while(r<R)add(s[++r]);
	while(l<L)del(s[l++]);
	while(r>R)del(s[r--]);
}
void solve(ll k,ll l,ll r,ll L,ll R)
{
	ll opt=L,i=(l+r)>>1;
	for(ll j=L;j<=min(R,i);j++)
	{
		move(j,i);
		if(f[i][k]>f[j][k-1]+sum)
		{
			f[i][k]=f[j][k-1]+sum;
			opt=j;
		}
	}
	if(l<i)solve(k,l,i-1,L,opt);
	if(r>i)solve(k,i+1,r,opt,R);
}
int main()
{
	scanf("%lld%lld%lld",&n,&m,&d);
	for(ll i=1;i<=n;i++)scanf("%lld",&a[i]),s[i]=s[i-1]^a[i];
	memset(f,63,sizeof(f)),f[0][0]=0;
	for(ll k=1;k<=m;k++)
	{
		l=1,r=0,memset(cnt,0,sizeof(cnt));
		solve(k,1,n,0,n);
	}
	printf("%lld\n",f[n][m]);
	return 0;
}
```

::::
