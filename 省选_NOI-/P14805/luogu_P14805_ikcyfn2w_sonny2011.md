noip 模拟赛 T2，场了，纪念一下。
## Solution
首先显然的思路是我们考虑枚举中间那个作为答案的那个在哪个位置，是哪种花，然后显然我们可以计算剩下的位置有多少中方案在这个前面，有多少种在后面，做背包 dp 可以轻松做到 $O(n^2 m^2)$。

然后考虑去优化掉一个。我们发现实际上枚举的就是一个时间，那么我们把所有时间合到一起处理，用一堆指针，指针总的变化次数是 $O(nm)$ 的，用回退背包可以做到 $O(nm^2)$。
## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define uint unsigned int
#define ull unsigned long long
#define lll __int128
#define ld long double
#define pb push_back
#define mk make_pair
#define ppcnt __builtin_popcount
bool ST;
const ll mod=1e9+7;
ll read()
{
    ll k=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k*f;
}
ll fpow(ll x,ll y=mod-2)
{
	ll res=1;
	while(y)
	{
		if(y&1)res=res*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return res;
}
int n,m;
ll a[510],d[510],inv[510];
vector<pair<int,int>> e;//a[first]/d[second]
int cnt[510];
ll dp[510];
void updata(int x)
{
	ll p=cnt[x]*inv[n]%mod,q=n*inv[n-cnt[x]]%mod;
	dp[0]=dp[0]*q%mod;
	for(int i=1;i<=m;++i)dp[i]=(dp[i]-p*dp[i-1])%mod*q%mod;
	cnt[x]++;
	p=cnt[x]*inv[n]%mod,q=(n-cnt[x])*inv[n]%mod;
	for(int i=m;i>=1;--i)dp[i]=(dp[i]*q+dp[i-1]*p)%mod;
	dp[0]=dp[0]*q%mod;
}
bool ED;
int main()
{
    // freopen("flower.in","r",stdin);
    // freopen("flower.out","w",stdout);
    std::ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    for(int i=1;i<=500;++i)inv[i]=fpow(i);
    n=read(),m=read();
    for(int i=1;i<=n;++i)a[i]=read();
    for(int i=1;i<=m;++i)d[i]=read();
    for(int i=1;i<=n;++i)for(int j=1;j<=m;++j)e.pb(mk(i,j));
    sort(e.begin(),e.end(),[](pair<int,int> x,pair<int,int> y){return a[x.first]*d[y.second]<a[y.first]*d[x.second];});
    dp[0]=1;
    ll ans=0,last=0;
    for(int l=0,r;l<n*m;l=r+1)
    {
    	r=l;
    	while(r<n*m&&a[e[l].first]*d[e[r].second]==a[e[r].first]*d[e[l].second])++r;
    	--r;
    	ll res=0,t=a[e[l].first]*fpow(d[e[l].second])%mod;
    	for(int i=0;i<=m/2;++i)(res+=dp[i])%=mod;
    	(ans+=res*(t-last))%=mod;
    	for(int i=l;i<=r;++i)updata(e[i].second);
    	last=t;
	}
	cout<<(ans%mod+mod)%mod;
    cerr<<"\ntime used: "<<1.0*clock()/CLOCKS_PER_SEC*1000<<"ms\n";
    cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<"mb";
    return 0;
}
```
