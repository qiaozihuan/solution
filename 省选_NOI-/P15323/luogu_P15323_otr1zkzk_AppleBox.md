首先，对于询问 $u$ 和 $v$，显然答案为以 $u$ 至 $v$ 的路径为根时 $u$ 和 $v$ 的子树大小之积。  
考虑先找出来一个叶子节点，从而求出所有点的子树大小。对于任意一个节点 $x$，询问所有除它以外的节点，显然问出来答案最小者即为一个叶子。
::::info[证明]
假设最终答案最小者为 $v$，若其不是叶子，则其必有一子节点 $w$，对于询问 $u$ 与 $w$，其答案为 $sz_u\times sz_w$，其中 $sz_i$ 表示子树 $i$ 的大小。而 $u$ 和 $v$ 的答案为 $sz_u\times sz_v$，显然 $sz_v>sz_w$，因而 $sz_u\times sz_w<sz_u\times sz_v$，与假设相矛盾。
::::

令 $sz_i$ 表示子树 $i$ 的大小，将叶子记作 $r$。考虑求出 $sz_i$，显然 $sz_i=sz_i\times 1=sz_i\times sz_r$，即 $i$ 与 $r$ 的答案。 

考虑如何判断 $v$ 是 $u$ 的儿子。显然，$(u,v)$ 的答案为 $sz_v \times (n-sz_v) $，那么我们可以通过这条性质判断 $v$ 是 $u$ 的儿子。

记 $fa_i$ 表示 $i$ 是否找到父亲，找到记为 $0$，反之为 $1$，初始全为 $1$。  
考虑按 $sz_u$ 从小到大枚举 $u$，寻找 $u$ 的儿子。  
每次找到一个 $fa_v=1$ 且 $sz_v<sz_u$ 的 $v$，判断其是否为 $u$ 的儿子。将成为 $u$ 的儿子的 $v$ 的 $fa$ 置为 $0$，并将 $u$ 的 $fa$ 置为 $1$。  
询问量级是 $O(n^2)$ 的，实际远低于这个值，加上记忆化就能过。  
::::success[代码]
```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#include<map>
using namespace std;
const int N=4e3+10;
int query(int u,int v);
int ask[N][N],sz[N],idx[N],bz[N];
map<pair<int,int> ,int> mp;
int Ask(int x,int y){
	if(ask[x][y]) return ask[x][y];
	ask[x][y]=ask[y][x]=query(x,y);
	return ask[x][y];
}
vector <pair<int, int> > guess(int n){
	vector<pair<int,int> >  ans;
	int u=1,val=1e9,v=1;
	for(int i=2;i<=n;++i)
		if(Ask(u,i)<=val) v=i,val=Ask(u,i);
	for(int i=1;i<=n;i++) {
		idx[i]=i;
		if(i!=v)sz[i]=Ask(i,v);
	}
	sz[v]=n;
	sort(idx+1,idx+n+1,[](int x,int y)->bool{return sz[x]<sz[y];});
	for(int iq=1;iq<=n;++iq){
		int i=idx[iq];
		if(sz[i]==1) {
			bz[i]=1;
			continue;
		}
		for(int jq=1;jq<=iq;++jq)if(bz[idx[jq]]){
			int j=idx[jq];
			if(sz[j]>=sz[i]) continue;
			if(Ask(i,j)==sz[j]*(n-sz[j])) ans.push_back({i,j}),bz[j]=0;
		}
		bz[i]=1;
	}
	return ans;
}
```
::::
