## 题意

给你两个字符串集合，问两两拼接起来后有多少对的前半和后半是循环同构的，保证拼接起来的长度一定为偶数。

## 题解

显然，容易发现，我们可以直接枚举较长的字符串去找较小的字符串。

不妨钦定 $|S|\ge|T|$，对于 $[S_{mid+1},S_{len}]$ 这一段，我们知道其拼接上 $T$ 后和 $[S_1,S_{mid}]$ 循环同构。

我们可以通过哈希枚举 $[S_{mid+1},S_{len}]$ 在 $[S_1,S_{mid}]$ 中出现的位置，进而确定 $T$ 的哈希值。

注意，对于同一个 $S$，如果多次求到了同样的 $T$ 的哈希值只能算一遍。

## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(i,a,b) for(register int i=(a);i<=(b);++i)
#define per(i,a,b) for(register int i=(a);i>=(b);--i)
#define edge(i,u) for(int i=head[u];i;i=e[i].next)
#define lc(u) tre[u].ls
#define rc(u) tre[u].rs
#define pii pair<int,int>
#define pdd pair<double,double>
#define mp(a,b) make_pair(a,b)
#define pb(a) push_back(a)
#define fst first
#define sed second
using namespace std;
const int N=2e6+10,M=1e6+10,inf=1e9,mod=1e9+7;
const int mod1=998244353,mod2=1004535809,base1=233,base2=2333;
int bs1[N<<1],bs2[N<<1];
struct hanser
{
	int val1,val2,len;
	hanser operator+(const hanser&b)
	{
		hanser g;
		g.len=len+b.len;
		g.val1=(1ll*val1*bs1[b.len]%mod1+b.val1)%mod1;
		g.val2=(1ll*val2*bs2[b.len]%mod2+b.val2)%mod2;
		return g;
	}
	hanser operator-(const hanser&b)
	{
		hanser g;
		g.len=len-b.len;
		g.val1=(val1-1ll*b.val1*bs1[g.len]%mod1+mod1)%mod1;
		g.val2=(val2-1ll*b.val2*bs2[g.len]%mod2+mod2)%mod2;
		return g;
	}
	bool operator==(const hanser&b)const
	{
		return len==b.len&&val1==b.val1&&val2==b.val2;
	}
	bool operator<(const hanser&b)const
	{
		if(len!=b.len)
		return len<b.len;
		if(val1!=b.val1)
		return val1<b.val1;
		return val2<b.val2;
	}
};
hanser hs[N<<1];
int n,m,lens,lent;
string s[N],t[N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	bs1[0]=bs2[0]=1;
	rep(i,1,2*N-1)
	{
		bs1[i]=(ll)bs1[i-1]*base1%mod1;
		bs2[i]=(ll)bs2[i-1]*base2%mod2;
	}
	cin>>n>>m>>lens>>lent;
	rep(i,1,n){cin>>s[i];s[i]=" "+s[i];}
	rep(i,1,m){cin>>t[i];t[i]=" "+t[i];}
	
	if(lent>lens)
	{
		swap(n,m);
		swap(lent,lens);
		rep(i,1,max(n,m))
		swap(s[i],t[i]);
	}
	int ans=0;
	map<hanser,int>q;
	rep(i,1,m)
	{
		hanser d={0,0,0};
		rep(j,1,lent)
		d=d+hanser{t[i][j],t[i][j],1};
		q[d]++;
	}
	rep(i,1,n)
	{
		int mid=(lens+lent)/2;
		rep(j,1,mid)
		hs[j]=hs[j-1]+hanser{s[i][j],s[i][j],1};
		rep(j,1,mid)
		hs[j+mid]=hs[j+mid-1]+hanser{s[i][j],s[i][j],1};
		int len=lens-mid;
		hanser sdt=hanser{0,0,0};
		rep(j,mid+1,lens)
		sdt=sdt+hanser{s[i][j],s[i][j],1};
		
		set<hanser>ls;
		rep(j,1,mid)
		if(hs[j+len-1]-hs[j-1]==sdt)
		ls.insert(hs[j+mid-1]-hs[j+len-1]);
		for(auto u:ls)ans+=q[u];
		
	}
	cout<<ans<<'\n';
}
```
