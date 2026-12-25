这里给出一种奇妙的 DP 做法。

首先，第一问是容易解决的，这个如当是求若干线段的最大不相交覆盖。

我们不妨将线段按右端点升序排序，并设 $f_i$ 表示前 i 天的最大答案，l 和 r 是当前线段的左右端点，则有转移：

$$
f_r=\max(f_{r-1},f_{l-1}+1)
$$

然而求字典序就有点麻烦了。

我们无法通过比较上一个选取的点来判断两个状态的字典序大小。也就是说，我们将两个状态的字典序看作两个字符串，求二者的最长公共前缀。（这样比较下一位就可以比较出字典序了。）

如何对于每个状态存下来这个字符串呢？

注意到状态在转移的时候，这个字符串的变化是非常小的，不妨就用主席树存下来。

然后找 LCP 就直接二分加哈希解决。

时空复杂度都是 $O(n\log n)$。
## code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(i,a,b) for(register int i=a;i<=b;++i)
#define low(i,a,b) for(register int i=a;i>=b;--i)
#define edge(i,u) for(int i=head[u];i;i=e[i].next)
#define lc(u) tre[u].ls
#define rc(u) tre[u].rs
#define pii pair<int,int>
#define pdd pair<double,double>
#define mp(a,b) make_pair(a,b)
using namespace std;
const int N=2e5+10,inf=1e9;
const int mod1=998244353,mod2=1004535809,base1=2333,base2=19260817;
const int base=550;
int bs1[N],bs2[N];
struct hanser
{
	int len,val1,val2;
	hanser operator+(const hanser&b)
	{
		hanser c;
		c.len=len+b.len;
		c.val1=((ll)val1*bs1[b.len]%mod1+b.val1)%mod1;
		c.val2=((ll)val2*bs2[b.len]%mod2+b.val2)%mod2;
		return c;
	}
	hanser operator-(const hanser&b)
	{
		hanser c;
		c.len=len-b.len;
		c.val1=(val1-(ll)b.val1*bs1[c.len]%mod1+mod1)%mod1;
		c.val2=(val2-(ll)b.val2*bs2[c.len]%mod2+mod2)%mod2;
		return c;
	}
	bool operator<(const hanser&b)const
	{
		if(len!=b.len)return len<b.len;
		if(val1!=b.val1)return val1<b.val1;
		return val2<b.val2;
	}
	bool operator==(const hanser&b)const
	{
		return len==b.len&&val1==b.val1&&val2==b.val2;
	}
};
struct sx
{
	int l,r;
	bool operator<(const sx&b)const
	{
		return r<b.r;
	}
}ls[N];
int f[N<<1],root[N<<1],n;
int lsh[N<<1],res_lsh;
int from[N<<1];
struct SGT
{
	int ls,rs;
	hanser hs;
}tre[N*24];
int res;
void pushup(int u)
{
	tre[u].hs=tre[lc(u)].hs+tre[rc(u)].hs;
}
void build(int &u,int l,int r)
{
	u=++res;
	if(l==r)
	{
		tre[u].hs={1,0,0};
		return;
	}
	int mid=(l+r)/2;
	build(lc(u),l,mid);
	build(rc(u),mid+1,r);
	pushup(u);
}
void add(int &u,int h,int l,int r,int x)
{
	u=++res;
	tre[u]=tre[h];
	if(l==r)
	{
		tre[u].hs={1,1,1};
		return;
	}
	int mid=(l+r)/2;
	if(x<=mid)add(lc(u),lc(h),l,mid,x);
	else add(rc(u),rc(h),mid+1,r,x);
	pushup(u);
}
bool check(int u,int v,int l,int r)
{
	if(l==r)
	return tre[u].hs.val1>tre[v].hs.val1;
	int mid=(l+r)/2;
	if(tre[lc(u)].hs==tre[lc(v)].hs)
	return check(rc(u),rc(v),mid+1,r);
	else
	return check(lc(u),lc(v),l,mid);
}
void getans(int u,int l,int r)
{
	if(l==r)
	{
		if(tre[u].hs.val1)cout<<l<<" ";
		return;
	}
	int mid=(l+r)/2;
	getans(lc(u),l,mid);
	getans(rc(u),mid+1,r);
}
vector<pii>line[N<<1];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	bs1[0]=bs2[0]=1;
	rep(i,1,N-1)
	{
		bs1[i]=(ll)bs1[i-1]*base1%mod1;
		bs2[i]=(ll)bs2[i-1]*base2%mod2;
	}
	
	cin>>n;
	rep(i,1,n)
	{
		cin>>ls[i].l>>ls[i].r;
		lsh[++res_lsh]=ls[i].l;
		lsh[++res_lsh]=ls[i].r;
	}
	sort(lsh+1,lsh+res_lsh+1);
	res_lsh=unique(lsh+1,lsh+res_lsh+1)-(lsh+1);
	
	rep(i,1,n)
	{
		int l=lower_bound(lsh+1,lsh+res_lsh+1,ls[i].l)-lsh;
		int r=lower_bound(lsh+1,lsh+res_lsh+1,ls[i].r)-lsh;
		line[r].push_back(mp(l,i));
	}
	build(root[0],1,n);
	int last=0;
	rep(i,1,res_lsh)
	{
		if(line[i].size())
		for(auto u:line[i])
		{
			int pos=u.second;
			int l=u.first;
			
			f[pos]=f[from[l-1]]+1;
			add(root[pos],root[from[l-1]],1,n,pos);
			
			from[i]=pos;
			if(f[last]>f[pos])
			{
				f[pos]=f[last];
				root[pos]=root[last];
				from[i]=last;
			}
			else if(f[last]==f[pos])
			{
				if(check(root[last],root[pos],1,n)||!f[pos])
				{
					root[pos]=root[last]; 
					from[i]=last;
				}
			}
			last=pos;
		}
		else
		from[i]=from[i-1];
	}
	
	cout<<f[from[res_lsh]]<<'\n';
	getans(root[from[res_lsh]],1,n);
	return 0;
}
```
