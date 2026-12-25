## 前言
闹麻了哈希调了半天，ACAM 倒是一遍过。
## 题意
给定 $n$ 个字符串 $s_{1\sim n}$，对于所有 $1\le i<j\le n$，求 $s_i+s_j$ 的 border 树，其中 $+$ 表示字符串的拼接操作。
## 做法
设 border 长度为 $x$，不妨根据 $x$ 的大小来分类讨论：
- $x\le|s_i|$：border 同时为 $s_i$ 的一个前缀和 $s_j$ 的一个后缀。考虑哈希，记录 $s_i$ 的所有前缀，枚举 $s_j$ 的后缀，然后哈希求出等于这个后缀的前缀有几个即可。
- $|s_i|<x\le|s_j|$：border 同时为 $s_i$ 后拼上 $s_j$ 的一个前缀和 $s_j$ 的一个后缀。显然的，$s_i$ 后拼上的前缀应当是 $s_j$ 的一个 border，不妨枚举，然后我们就需要求出：等于 $s_j$ 去掉后面的那个 border 以后（设其长度为 $y$，就是 $s_{i,1\sim|s_j|-y}$）得到的字符串的后缀的 $s_i$ 的个数。可以 ACAM 求出。具体的，对 $s_{1\sim n}$ 建出 ACAM（$|s_{j,1\sim|s_j|-y}|$ 长度小于 $s_j$，故即使 $i$ 的范围扩大到 $[1,n]$，由题目中的限制我们知道只有 $i<j$ 可能有贡献），求出所有满足条件的 $y$，然后找到 $s_{j,1\sim|s_j|-y}$ 对应的 ACAM 上的节点，其在 fail 树中的祖先即为满足条件的 $s_i$。
- $x>|s_j|$：设 $s_i$ 的一个后缀为 $a$，$s_j$ 的一个前缀为 $b$，假定 $a$ 和 $b$ 满足条件，则有 $a+s_j=s_i+b$。显然的，$a$ 和 $b$ 分别为 $s_i$ 和 $s_j$ 的一个 border。更改条件有：$s_{j,1\sim|s_j|-|b|}=s_{i,|a|+1\sim|s_i|}$，枚举前面那个，哈希存储后面那个即可。

考虑用 `map` 来维护哈希，时间复杂度为 $O(n\log n)$。
:::info[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
//#define int long long
using namespace std;
const int N=1e6+5,base=13331;
class ACAM
{
	private:
		int tot,e[N][26],fail[N],tag[N],que[N],in[N];
		ll cnt[N];
	public:
		void insert(string s)
		{
			int u=0;
			for(char c:s)
			{
				if(!e[u][c-'a'])e[u][c-'a']=++tot;
				u=e[u][c-'a'];
			}
			tag[u]++;
		}
		void init()
		{
			int frt=1,bck=0;
			for(int i=0;i<26;i++)
				if(e[0][i])que[++bck]=e[0][i];
			for(;frt<=bck;)
			{
				int u=que[frt++];
				for(int i=0;i<26;i++)
				{
					int&v=e[u][i];
					if(v)fail[v]=e[fail[u]][i],que[++bck]=v;
					else v=e[fail[u]][i];
				}
			}
		}
		void query(string s,bool*flg)
		{
			int u=0,n=s.size()-1;
			for(int i=1;i<=n;i++)
			{
				char c=s[i];
				u=e[u][c-'a'],cnt[u]+=(flg[i]?1:0);
			}
		}
		ll solve()
		{
			for(int i=1;i<=tot;i++)in[fail[i]]++;
			int frt=1,bck=0;
			for(int i=1;i<=tot;i++)
				if(!in[i])que[++bck]=i;
			for(;frt<=bck;)
			{
				int u=que[frt++];
				cnt[fail[u]]+=cnt[u];
				if(!(--in[fail[u]]))que[++bck]=fail[u];
			}
			ll res=0;
			for(int i=1;i<=tot;i++)res+=tag[i]*cnt[i];
			return res;
		}
}ac;
bool flg[N];
ull pw[N];
string s[N];
ull hsh1[N],hsh2[N];
map<ull,ll>mp1,mp2;
signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	pw[0]=1;
	for(int i=1;i<N;i++)pw[i]=1ll*pw[i-1]*base;
	int n;cin>>n;
	for(int i=1;i<=n;i++)cin>>s[i],ac.insert(s[i]);
	ac.init();
	ll ans=0;
	for(int i=1,m;i<=n;i++)
	{
		ans+=i-1,m=s[i].size(),s[i]=' '+s[i];
		int t1=ans;
		for(int j=1;j<=m;j++)hsh1[j]=1ll*hsh1[j-1]*base+s[i][j];
		for(int j=m;j>=1;j--)hsh2[j]=1ll*pw[m-j]*s[i][j]+hsh2[j+1],ans+=mp1[hsh2[j]];
		int t2=ans;
		for(int j=1;j<=m;j++)
		{
			mp1[hsh1[j]]++;
			if(j==m)continue;
			flg[m-j]=(hsh1[j]==hsh2[m-j+1]);
			if(hsh1[j]==hsh2[m-j+1])ans+=mp2[hsh1[m-j]];
		}
		for(int j=1;j<m;j++)
			if(hsh1[j]==hsh2[m-j+1])mp2[hsh2[j+1]]++;
		ac.query(s[i],flg);
	}
	cout<<ans+ac.solve();
	return 0;
}
```
:::
