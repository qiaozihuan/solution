很容易看成串串题。

## 思路

首先发现最大出现次数一定是由单个字母贡献的，于是我们可以统计出每个字母出现次数的前缀和，前缀和相减即可得到最大出现次数。

考虑什么时候能拓展长度。发现某个区间内的最频繁字母之后如果都是同一个字母，则长度可拓展，否则不可拓展。考虑对长度的拓展关系建边，由前一个字母连向后一个字母，这样可以得到一个点数为 $\Sigma$ 的有向图，容易发现从图上的任意一个最频繁字母出发走到的无环最长路就是最长长度。

考虑预处理每个位置的字母之后的第一个不匹配点，即第一个不能拓展的 $r$，是可以 $O(n)$ 预处理的。

时间复杂度 $O(n\Sigma+q\Sigma\log n)$。

## 代码

```cpp
#include <bits/stdc++.h>
//#include <bits/extc++.h>
//#define int long long
#define INLINE inline __attribute__((always_inline))
#define __BEGIN_MULTITEST__ \
	signed T; \
	cin>>T; \
	while(T--) \
	{
#define __END_MULTITEST__ }
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using namespace std;
//using namespace __gnu_cxx;
//using namespace __gnu_pbds;
const int N=5e5+5,L=26,inf=2e9;
int n,q;
string s;
int lst[L],to[L];
basic_string<int> pos[L];
char nxt[L][N];
int cnt[L][N],alt[L][N];
bitset<L> vis;
signed main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
//	__BEGIN_MULTITEST__
	cin>>n>>q>>s;
	s=' '+s;
	for(int i=1;i<=n;i++)
		pos[s[i]-'a'].push_back(i);
	for(int i=1;i<=n;i++) for(int j=0;j<L;j++) cnt[j][i]=cnt[j][i-1]+(j==s[i]-'a');
	for(int j=0;j<L;j++)
	{
		if(pos[j].empty()) continue;
		int len=pos[j].size();
		for(int i=0;i<len;i++)
			if(pos[j][i]+1<=n)
				nxt[j][i]=s[pos[j][i]+1];
			else
				nxt[j][i]='#';
		alt[j][len-1]=inf;
		for(int i=len-2;i>=0;i--)
			if(nxt[j][i]==nxt[j][i+1])
				alt[j][i]=alt[j][i+1];
			else
				alt[j][i]=pos[j][i+1];
	}
	while(q--)
	{
		int l,r,sum=0;
		cin>>l>>r;
		for(int i=0;i<L;i++)
			sum=max(sum,cnt[i][r]-cnt[i][l-1]);
		memset(to,0xff,sizeof to);
		for(int i=0;i<L;i++)
		{
			if(cnt[i][r]-cnt[i][l-1]!=sum) continue;
			auto it=lower_bound(pos[i].begin(),pos[i].end(),l);
			if(it==pos[i].end()||*it>r) continue;
			int id=it-pos[i].begin(),p=*it;
			if(s[r]-'a'==i) continue;
			if(p+1>r||alt[i][id]<=r) continue;
			to[i]=s[p+1]-'a';
		}
		int ans=1;
		for(int i=0;i<L;i++)
		{
			if(cnt[i][r]-cnt[i][l-1]!=sum) continue;
			int cur=i,len=0;
			vis.reset();
			while(~cur&&!vis[cur])
				vis[cur]=1,len++,cur=to[cur];
			ans=max(ans,len);
		}
		cout<<ans<<'\n';
	}
//	__END_MULTITEST__
	return 0;
}
```
