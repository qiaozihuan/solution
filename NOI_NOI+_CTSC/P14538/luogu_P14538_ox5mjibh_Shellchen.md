维护下标上的集合 $I$ 和值域上的集合 $X$，表示出现两次的数下标在 $I$ 中，值在 $X$ 中。

每次操作，将 $I$ 分成 $L$ 和 $R$ 两个集合，再开两个值域上的集合 $A$ 和 $B$。扫一遍 $X$，如果当前值在 $L$ 中则加入 $A$，否则加入 $B$。

之后：

- 如果 $|A|<|L|$：说明出现两次的数下标在 $L$ 中，值在 $A$ 中，递归处理。
- 否则一定有 $|A|=|L|$。扫一遍 $A$，如果在 $R$ 中就直接返回这个值。
- 如果还没有找到结果，那么出现两次的数一定下标在 $R$ 中，值在 $B$ 中，递归处理。

设 $|I|=n$，那么操作次数 $f(n)$ 最坏为 $n+\max(f(|L|-1),|L|+f(n-x))$。用 DP 找出最优的 $|L|$ 即可。$f(99)=254$，可以过题。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
// #define int long long
#define ui unsigned int
#define i128 __int128_t
#define u128 __uint128_t
#define i16 short
#define u16 unsigned i16
#define fi first
#define se second
#define pii pair<int,int>
#define lowbit(x) ((x)&(-(x)))
#ifdef int
#define i32 signed
#define u32 unsigned
#define inf 1e18
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#else
#define ll long long
#define ull unsigned ll
#define inf 1e9
#define infl 1e18
#define popc(x) __builtin_popcount(x)
#define ctz(x) __builtin_ctz(x)
#define clz(x) __builtin_clz(x)
#define popcl(x) __builtin_popcountll(x)
#define ctzl(x) __builtin_ctzll(x)
#define clzl(x) __builtin_clzll(x)
#define pll pair<ll,ll>
#endif
#define double long double
#define sqrt(x) sqrtl(x)
#define cbrt(x) cbrtl(x)
#define pow(x,y) powl(x,y)
#define sin(x) sinl(x)
#define cos(x) cosl(x)
#define tan(x) tanl(x)
#define push emplace
#define pb emplace_back
#define pf emplace_front
#define ppb pop_back
#define ppf pop_front
const int N=4e6+10,mod=998244353;
bool chiedi(vector<int>S, int x);
int f[105],g[105];
vector<int>vec;
void init()
{
	memset(f,0x3f,sizeof(f));
	f[0]=f[1]=0;
	for(int i=2;i<=99;i++) for(int j=1;j<i;j++)
	{
		int t=i+max(f[j-1],j+f[i-j]);
		if(t<f[i]) f[i]=t,g[i]=j;
	}
}
int solve(int l,int r,vector<int>o)
{
	if(o.size()==1) return o[0];
	vector<int>p,x,y;
	int len=g[o.size()],mid=l+len-1;
	for(int i=l;i<=mid;i++) p.pb(i);
	for(auto v:o)
	{
		if(chiedi(p,v)) x.pb(v);
		else y.pb(v);
	}
	if(x.size()<len) return solve(l,mid,x);
	p.clear();
	for(int i=mid+1;i<=r;i++) p.pb(i);
	for(auto v:x) if(chiedi(p,v)) return v;
	return solve(mid+1,r,y);
}
int delibera(int n)
{
	if(!f[n])
	{
		for(int i=0;i<n;i++) vec.pb(i);
		init();
	}
	return solve(0,n,vec);
}
#ifndef ONLINE_JUDGE
int n=99,a[N],cnt;
mt19937_64 rd(time(0));
bool chiedi(vector<int>S,int x)
{
    cnt++;
	bool s=0;
    for(auto v:S) if(a[v]==x) s=1;
    return s;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	for(int i=1;i<=1000;i++)
	{
		cnt=0;
		int x=rd()%n;
		for(int i=0;i<n;i++) a[i]=i;
		a[n]=x;
		shuffle(a,a+n+1,rd);
		if(delibera(n)==x) cout<<"ok "<<cnt<<" queries\n";
		else cout<<"wa\n",exit(0);
	}
	return 0;
}
#endif
```
:::
