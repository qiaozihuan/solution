做完看题解，发现只有我唐诗交了几十发，断断续续改了几周。

假定数列中全是质数，那我们就只需要判断每个质数的出现次数就可以快速计算答案。

但数列显然不可能只有质数，但我们发现不同质数的贡献独立。

如果一个数 $k$，没有 $\le \sqrt{k}$ 的因数，那他显然是一个质数。

于是我们考虑根号分治，把 $\le \sqrt{V}$ 的所有质数所贡献的答案预处理出来。此时因为每个数 $\le \sqrt{V}$ 的所有质数贡献已经算了，算过的我们可以除掉，所以所有 $a_i$ 都是质数（或 $1$）。

所以再把 $> \sqrt{V}$ 的质数答案算出来，最后乘上去即可。

于是我们得到了一次操作 $O(n)$ 的暴力。

题目可以接受根号复杂度，所以套一个莫队就可以了。

需要注意的是，莫队删除的时候是在做除法，需要逆元处理。


代码：

```cpp
#include<bits/stdc++.h>
#define N 100005
#define mod 998244353ll 
#define int long long
#define rd read()
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 100000, stdin), pa == pb) ? EOF : *pa++
static char buf[100000], * pa(buf), * pb(buf);
using namespace std;
inline int read()
{
	register int x=0,s=gc;
	while(s<'0'||s>'9')s=gc;
	while(s>='0'&&s<='9')x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
bitset<N> is;
int a[N],n,m,len,res1=1,res2=1;
int ans[N],pw[N],row[N],inv[N];
int V,tp[N],tp2[N],cnt[N],tot=0;
vector<int> prime;
struct qre{int l,r,id;}q[N];
bool cmp(const qre &x,const qre &y)
{
	int a=x.l/len,b=y.l/len;
	if(a!=b)return a<b;
	return (x.r>y.r)^(a&1);
}
int fpow(int x){int y=mod-2,re=1;while(y){if(y&1)(re*=x)%=mod;(x*=x)%=mod;y>>=1;}return re;}
void add(int x){if(x!=1)(res1*=pw[row[x]+cnt[x]])%=mod,++cnt[x];}
void del(int x){if(x!=1)--cnt[x],(res2*=pw[row[x]+cnt[x]])%=mod;}
void getprime(int v)
{
	is[1]=1;
	for(int i=2;i<=v;i++)
		if(!is[i])
		{
			prime.push_back(i);
			for(int j=i*i;j<=v;j+=i)is[j]=1;
		}
}
void init()
{
	inv[0]=inv[1]=1;
	for(int i=2;i<=V;i++)inv[i]=((mod-mod/i)*inv[mod%i])%mod;
	for(auto x:prime)
	{
		tp[0]=x;
		for(int i=1;i<=n;i++)tp[i]=(tp[i-1]*tp[i-1])%mod;
		for(int i=x;i<=V;i*=x)
		{
			for(int j=1;j<=n;j++)tp2[j]=tp2[j-1]+(a[j]%i==0);
			for(int j=1;j<=m;j++)(ans[j]*=tp[tp2[q[j].r]-tp2[q[j].l-1]]%mod*inv[x]%mod)%=mod;
		}
		for(int i=1;i<=n;i++)while(a[i]%x==0)a[i]/=x;
	}
}
signed main()
{
	n=rd,m=rd;len=n/max(sqrt(m),1.0);len=max(len,1ll);
	for(int i=1;i<=n;i++)a[i]=rd,V=max(V,a[i]);
	for(int i=1;i<=m;i++)q[i]={rd,rd,i},ans[i]=1;
	getprime(sqrt(V)),init();
	for(int i=1;i<=n;i++)++cnt[a[i]];
	for(int i=2;i<=V;i++)
		if(cnt[i])
		{
			pw[row[i]=++tot]=i;
			while(--cnt[i])++tot,pw[tot]=(pw[tot-1]*pw[tot-1])%mod;
		}
	sort(q+1,q+m+1,cmp);int l=1,r=0;
	for(int i=1;i<=m;i++)
	{
		while(l>q[i].l)add(a[--l]);
		while(r<q[i].r)add(a[++r]);
		while(l<q[i].l)del(a[l++]);
		while(r>q[i].r)del(a[r--]);
		(ans[q[i].id]*=res1%mod*fpow(res2))%=mod;
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<'\n';
	return 0;
}
```
当时写的时候，莫队的排序写错了，结果 WA+TLE 改了好久，大家写代码是一定要认真。
