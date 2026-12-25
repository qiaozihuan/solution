## 思路

SAM 板子题。

考虑建出 SAM，统计出现次数只需在插入时把节点 $\operatorname{size}$ 设为 $1$，最后 dfs 即可。

考虑每个状态对答案的贡献。发现一个状态对应的子串大小是 $\operatorname{len}(i)-\operatorname{len}(\operatorname{link}(i))$，将贡献累加到对应位置即可。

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
const int N=1e6+5,S=26;
basic_string<int> e[N<<1];
struct SAM
{
	int mp[N<<1][S],lnk[N<<1],len[N<<1],sz[N<<1];
	int cnt=1,lst=1;
	void _Insert(int c)
	{
		int cur=++cnt,u=lst;
		sz[cur]=1;
		len[cur]=len[u]+1;
		while(u&&!mp[u][c])
			mp[u][c]=cur,u=lnk[u];
		if(!u)
			lnk[cur]=1;
		else
		{
			int x=mp[u][c];
			if(len[x]==len[u]+1)
				lnk[cur]=x;
			else
			{
				int tmp=++cnt;
				len[tmp]=len[u]+1;
				for(int i=0;i<S;i++)
					mp[tmp][i]=mp[x][i];
				while(u&&mp[u][c]==x)
					mp[u][c]=tmp,u=lnk[u];
				lnk[tmp]=lnk[x];
				lnk[cur]=lnk[x]=tmp;
			}
		}
		lst=cur;
	}
	void _Build(string s) {for(auto i:s) _Insert(i-'a');}
	void dfs(int u)
	{
		for(auto v:e[u])
			dfs(v),sz[u]+=sz[v];
	}
}sam;
string s;
ll ans[N]; 
signed main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
//	__BEGIN_MULTITEST__
	cin>>s;
	sam._Build(s);
	for(int i=2;i<=sam.cnt;i++)
		e[sam.lnk[i]].push_back(i);
	sam.dfs(1);
	for(int i=2;i<=sam.cnt;i++)
		ans[sam.sz[i]]+=sam.len[i]-sam.len[sam.lnk[i]];
	for(int i=1;i<=s.length();i++)
		cout<<ans[i]<<'\n'; 
//	__END_MULTITEST__
	return 0;
}
```
