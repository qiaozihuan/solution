考虑所有可能的目标大小有：$\forall i\in [1,n],j\in [1,d],\frac{a_i}{j}$ 是可能的目标大小，因为只有能够将某块全部切成目标大小才能使得切割次数减少一。  
首先有两个问题：如何最小化次数，和判定是否能够切出足够数量的。  
第二个问题可以二分，复杂度 $O(n\log (nd))$。
第一个问题，考虑优先选择整除的那些块，选择的越多减少的次数也就越多，所以按照从小到大选择。剩下的就是只能一刀一块了。  
实现上，我们可以将每个 $a_i/j$ 化简后相同的放到一起，然后跑上面的贪心。
复杂度 $O(nd\log (nd))$。

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL N=2e4+10;
LL n,d,A[N],TOT;
vector<LL> f[N*100];
struct zxz { LL a,b,w; }t[N*100];
LL gcd(LL a,LL b) { return !b?a:gcd(b,a%b); }
bool cmp(zxz a,zxz b) { return (__int128)a.a*b.b<(__int128)a.b*b.a; }
bool check(LL x)
{
	LL a=t[x].a,b=t[x].b;
	__int128 cnt=0;
	for(int i=1;i<=n;i++) cnt+=(__int128)A[i]*b/a;
	return cnt>=d;
}
void solve()
{
	scanf("%lld%lld",&n,&d); LL tot=0;
	for(LL i=1,a,g;i<=n;i++)
	{
		scanf("%lld",&a); A[i]=a;
		for(int j=1;j<=d;j++)
			g=gcd(a,j),t[++tot]={a/g,j/g,j};
	}
	sort(t+1,t+tot+1,cmp); LL t2=0;
	for(int i=1;i<=tot;i++)
	{
		if(t[i].a!=t[t2].a||t[i].b!=t[t2].b) t[++t2]=t[i];
		f[t2].push_back(t[i].w);
	}
	tot=t2;
	LL l=0,r=tot+1,mid;
	while(l+1<r)
		if(check(mid=(l+r)>>1)) l=mid;
		else r=mid;
	LL ans=1e18;
	for(int i=1;i<=l;i++)
	{
		LL cnt=d,res=0;
		sort(f[i].begin(),f[i].end());
		for(auto j:f[i])
		{
			if(cnt<j) res+=cnt,cnt=0;
			else res+=j-1,cnt-=j;
		}
		ans=min(ans,res+cnt);
	}
	printf("Case #%lld: %lld\n",++TOT,ans);
	for(int i=1;i<=tot;i++) f[i].clear();
}
int main()
{
	LL T; scanf("%lld",&T);
	while(T--) solve();
	return 0;
}
```
::::
