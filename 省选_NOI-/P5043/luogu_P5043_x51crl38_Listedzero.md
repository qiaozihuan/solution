### 题目分析

本题难点在于对树的表示方法。对于本质上同构的树，我们考虑重新表示出这些树，用重心来作为它的新根节点。再利用树哈希表示根节点所在的所有子树的形态，递归的推出根节点的树哈希值，用这个树哈希值来表示此类同构树。

需要注意的是，树哈希对于根的选择敏感，例如本质同构且有两个重心的树，分别以两个不同的重心作为根进行哈希计算，结果是不同的。这种情况下，取两个哈希值的最值作为这颗树的哈希值即可。

### 参考代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int N=1e5+10,mod=998244353;
int T,n,sz[N],maxsub[N];
ull ha[N],ret[N];
vector<int>e[N];
vector<int>rt;


const ull mask=mt19937_64(time(nullptr))();
ull shift(ull x){
	x^=mask;
	x^=x<<13;
	x^=x>>7;
	x^=x<<17;
	x^=mask;
	return x;
}


void find(int u,int fa){
	sz[u]=1;
	for(auto v:e[u]){
		if(v==fa) continue;
		find(v,u);
		sz[u]+=sz[v];
		maxsub[u]=max(maxsub[u],sz[v]);
	}
	maxsub[u]=max(maxsub[u],n-sz[u]);
	if(maxsub[u]<=n/2) rt.push_back(u);
}


void dfs(int u,int fa){
	ha[u]=1;
	vector<ull>hashv;
	for(auto v:e[u]){
		if(v==fa) continue;
		dfs(v,u);
		hashv.push_back(ha[v]);
	}
	for(ull val:hashv) ha[u]+=shift(val);
}


void work(int t){
	int root;
	for(int u=1,v;u<=n;u++){
		cin>>v;
		if(!v){ root=u;continue; }
		e[u].push_back(v);
		e[v].push_back(u);
	}

	find(root,-1);
	ull hash1=0,hash2=0;
	dfs(rt[0],-1);hash1=ha[rt[0]];
	if(rt.size()==2){
		dfs(rt[1],-1);
		hash2=ha[rt[1]];
		ret[t]=min(hash1,hash2);
	}
	else ret[t]=hash1;

	memset(maxsub,0,sizeof(maxsub));
	for(int i=1;i<=n;i++) e[i].clear();
	rt.clear();
}


signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>T;
	for(int i=1;i<=T;i++){
		cin>>n;
		work(i);
	}
	for(int i=1;i<=T;i++){
		bool use=1;
		for(int j=1;j<i;j++)
			if(ret[j]==ret[i]){ 
				use=0;
				cout<<j<<'\n';
				break; 
			}
		if(use) cout<<i<<'\n';
	}
	return 0;
}
```
