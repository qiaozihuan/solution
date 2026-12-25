抽象做法。模拟赛题，但是哈希爆炸了……

Link: [[Luogu]](https://www.luogu.com.cn/problem/P9196)

### 题意

给定 $N$ 个仅包含字符 `A`、`G`、`U`、`C` 的字符串 $S_i$，有 $M$ 次询问，第 $j$ 次给出两个字符串 $P_j,Q_j$，问有多少字符串满足 $P_j$ 是其前缀且 $Q_j$ 是其后缀。

- $1\le N,M,|S_i|,|P_j|,|Q_j|\le 10^5$；
- $\sum|S_i|,\sum|P_j|,\sum|Q_j|\le 2\times 10^6$。

### 思路

没有想到两个 Trie 的做法，但是由于最近启发式合并做多了，搞出来一个抽象做法。

首先，对前缀和后缀分开考虑。要求的值即为 Trie 树上指定的前缀对应的点的子树内有多少串的后缀等于指定的后缀。

于是我们建一个 Trie，插入每个串 $S_i$ 并在其对应位置上开一个哈希表，当作桶存储 $S_i$ 的每个后缀的哈希值。之后，我们离线操作，把每个操作挂在这个操作的前缀在 Trie 上对应的点上（如果没有这样的点答案就是 $0$，直接忽略）。

接着，我们对 Trie 进行 DFS。对于每个点，先遍历其儿子，并在过程中维护当前点及其已经遍历的子孙的后缀组成的桶。对于每个新遍历的儿子，将当前的桶与该儿子的桶进行启发式合并，即遍历其中较小的桶，并将其中的元素加入另一个桶。遍历完所有儿子后，我们就可以处理当前点上的询问，每个询问的答案即为询问的后缀在桶中的出现次数。

容易证明，时间复杂度为 $O((\sum|S_i|)\log(\sum|S_i|))$，略微精细处理即可轻松通过本题，跑得飞快（没在最优解最后一页）。

### 代码

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#define ull unsigned
//卡空间用的 unsigned（本题可以用 unsigned long long 获得更大的正确率和常数）
#define pb push_back
#define SZ(x) (int)((x).size())
using namespace std;
const int N=2e6+5,M=1e5+5;
const ull B=1e9+7;
int n,m,o[M],cnt,to[200];
ull q[M],d[4];
char s[M];
mt19937 rnd(time(0));
__gnu_pbds::gp_hash_table<ull,int> mp[M];
//卡常用的 pbds 的 gp_hash_table
struct Trie{
	int t[N][4],tot,fl[N];
	vector<int> ve[N];
	inline void ins(){
		int l=strlen(s),u=0;ull v=0;
		for(int i=0;i<l;i++){
			if(!t[u][to[(int)s[i]]])t[u][to[(int)s[i]]]=++tot;
			u=t[u][to[(int)s[i]]];
		}if(!fl[u])fl[u]=++cnt;
		for(int i=l-1;~i;i--)v=v*B+d[to[(int)s[i]]],mp[fl[u]][v]++;
	}//插入一个字符串
	inline void qry(int id){
		int l=strlen(s),u=0;
		for(int i=0;i<l;i++){if(!t[u][to[(int)s[i]]])return;u=t[u][to[(int)s[i]]];}
		ve[u].pb(id);
	}//挂一个询问
	int dfs(int u=0){
		for(int i=0;i<4;i++)if(t[u][i]){
			int v=dfs(t[u][i]);if(!fl[u]){fl[u]=v;continue;}
			if(SZ(mp[fl[u]])<SZ(mp[v]))swap(fl[u],v);
			for(auto i:mp[v])mp[fl[u]][i.first]+=i.second;
			mp[v].clear();
		}
		for(int v:ve[u])if(mp[fl[u]].find(q[v])!=mp[fl[u]].end())o[v]=mp[fl[u]][q[v]];
		return fl[u];
	}
}T;
signed main(){
	ios::sync_with_stdio(false);cin.tie(0),cout.tie(0);
	cin>>n>>m;to['U']=1,to['G']=2,to['C']=3;
	for(int i=0;i<4;i++)d[i]=rnd();
	for(int i=1;i<=n;i++)cin>>s,T.ins();
	for(int i=1;i<=m;i++){
		cin>>s,T.qry(i),cin>>s;
		for(int j=strlen(s)-1;~j;j--)q[i]=q[i]*B+d[to[(int)s[j]]];
	}T.dfs();
	for(int i=1;i<=m;i++)cout<<o[i]<<'\n';
	return 0;
}
```

（逃
