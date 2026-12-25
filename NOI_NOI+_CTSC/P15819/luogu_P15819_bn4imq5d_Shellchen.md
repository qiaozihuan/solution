紫？

套路地，二分答案，大于等于答案的设为 $1$，小于的设为 $0$。

直接模拟这个过程，往一个队列里插入所有数，维护的是最少需要放多少个 $1$ 才能让这一位变成 $1$。那么初始如果是 $1$ 就插入 $0$，是 $0$ 就插入 $+\infty$，不确定就插入 $1$。

每次显然就是取出队列开头的三个数，往队尾插入它们中两个较小的数之和（因为你需要两个 $1$ 才能插入 $1$），最后判断队列中唯一的数是否小于等于不确定的 $1$ 的个数即可。

复杂度 $O(n\log V)$，其中 $V$ 是值域。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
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
#define u32 unsigned i32
#define inf 1e12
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
#define push emplace
#define pb emplace_back
#define pf emplace_front
#define ppb pop_back
#define ppf pop_front
#define fileio(s) freopen(s".in","r",stdin);freopen(s".out","w",stdout)
const int N=1e6+10,mod=1e9+7;
int a[N];
int b[N];
int n,m;
queue<int>q;
bool check(int x)
{
	q=queue<int>();
	int c2=0;
	for(int i=1;i<=n-m;i++) if(b[i]>=x) c2++;
	for(int i=1;i<=n;i++)
	{
		if(!a[i]) q.push(1);
		else if(a[i]>=x) q.push(0);
		else q.push(inf);
	}
	while(q.size()>1)
	{
		int x=q.front();q.pop();
		int y=q.front();q.pop();
		int z=q.front();q.pop();
		q.push(x+y+z-max({x,y,z}));
	}
	return q.front()<=c2;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int p,x;
		cin>>p>>x;
		a[x]=p;
	}
	for(int i=1;i<=n-m;i++) cin>>b[i];
	int l=1,r=1e9,ans=0;
	while(l<=r)
	{
		int mid=l+r>>1;
		if(check(mid)) ans=mid,l=mid+1;
		else r=mid-1;
	}
	cout<<ans;
	return 0;
}
```
:::
