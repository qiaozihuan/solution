# 分析
无法用直觉推出必胜策略的博弈，考虑使用 SG 函数。

记 $SG_u$ 为游戏状态为以 $u$ 为根的子树时该游戏的 SG 函数值。其有两种后继状态，一种是删除 $u$ 节点，剩下的是 $u$ 的所有子树，将这些子树的 SG 值异或起来可以得到。一种是删除某个儿子 $v$ 内的个节点，其 SG 值为除 $v$ 以外所有 $u$ 的儿子的 SG 值异或和，再异或上 $v$ 为根的子树的某个后继状态。

整个游戏的 SG 值即为每棵树的根节点 SG 值的异或和。

我们考虑用 01Trie 维护每个节点的所有后继状态异或值，需要支持以下操作：
- 向某个 01Trie 加入一个数。
- 将某个 01Trie 整体异或某个数。
- 将两个 01Trie 合并。
- 求某个 01Trie 的 Mex。

我们在普通 01Trie 的基础上为每个节点记录一个 $tag$，表示该节点需要异或某个数，像线段树一样每访问一个节点就将其 $tag$ 下推至子节点。这样就能实现整体异或。

求 Mex 只需在 01Trie 上从根往下找，如果这一位为 $0$ 的子节点已满，这一位就为 $1$，否则这一位为 $0$。

合并 01Trie 可以仿照线段树合并的方法进行合并，复杂度与线段树合并相同，为 $O(n\log{n})$。

总时间复杂度：$O(n\log{n})$。

# AC 代码
```cpp
#include<iostream>
#include<vector>
using namespace std;

const int N = 100010;

namespace zero_one_trie{
	const int M = N*40;
	int nxt[M][2],sum[M],vis[M],tag[M],triesz;
	int root[N];
	
	int newnode(){
		++triesz;
		nxt[triesz][0] = nxt[triesz][1] = sum[triesz] = vis[triesz] = tag[triesz] = 0;
		return triesz;
	}
	
	void build(int n){
		triesz = 0;
		nxt[0][0] = nxt[0][1] = sum[0] = vis[0] = tag[0] = 0;
		for(int i = 1;i <= n;i++) root[i] = newnode();
	}
	
	void pushdown(int idx,int dep){
		if(nxt[idx][0]) tag[nxt[idx][0]] ^= tag[idx];
		if(nxt[idx][1]) tag[nxt[idx][1]] ^= tag[idx];
		if(tag[idx]&(1<<dep)) swap(nxt[idx][0],nxt[idx][1]);
		tag[idx] = 0;
	}
	
	void insert(int u,int x){
		int pos = root[u];
		for(int i = 30;i >= 0;i--){
			int a = (x>>i)&1;
			pushdown(pos,i);
			if(nxt[pos][a]==0) nxt[pos][a] = newnode();
			pos = nxt[pos][a];
		}
		if(vis[pos]==0){
			pos = root[u];
			for(int i = 30;i >= 0;i--){
				int a = (x>>i)&1;
				pos = nxt[pos][a];
				++sum[pos];
			}
		}
		vis[pos]++;
	}
	
	void Xor(int u,int x){
		tag[root[u]] ^= x;
	}
	
	int Mex(int u){
		int pos = root[u],cnt = 0;
		for(int i = 30;i >= 0;i--){
			pushdown(pos,i);
			if(nxt[pos][0]&&sum[nxt[pos][0]]==(1<<i)){
				cnt += (1<<i);
				if(nxt[pos][1]==0) return cnt;
				pos = nxt[pos][1];
			}
			else{
				if(nxt[pos][0]==0) return cnt;
				pos = nxt[pos][0];
			}
		}
		return cnt;
	}
	
	int merge(int posa,int posb,int dep){
		if(posa==0||posb==0) return posa+posb;
		if(dep==-1){
			vis[posa] += vis[posb];
			sum[posa] |= sum[posb];
			return posa;
		}
		pushdown(posa,dep);pushdown(posb,dep);
		nxt[posa][0] = merge(nxt[posa][0],nxt[posb][0],dep-1);
		nxt[posa][1] = merge(nxt[posa][1],nxt[posb][1],dep-1);
		sum[posa] = sum[nxt[posa][0]]+sum[nxt[posa][1]];
		return posa;
	}
	
	void merge(int u,int v){
		if(u==v) return;
		merge(root[u],root[v],30);
	}
	
}
namespace game{
	int n,m;
	vector<int> e[N];
	
	int sg[N],x[N],vis[N];
	
	void dfs(int u,int fa){
		vis[u] = 1;
		using namespace zero_one_trie;
		for(auto v : e[u]){
			if(v==fa) continue;
			dfs(v,u);
			x[u] ^= sg[v];
		}
		insert(u,x[u]);
		for(auto v : e[u]){
			if(v==fa) continue;
			Xor(v,x[u]^sg[v]);
			merge(u,v);
		}
		sg[u] = Mex(u);
	}
}

signed main(){
	int t;
	cin>>t;
	while(t--){
		using namespace game;
		cin>>n>>m;
		zero_one_trie::build(n);
		for(int i = 1;i <= m;i++){
			int u,v;
			cin>>u>>v;
			e[u].push_back(v);
			e[v].push_back(u);
		}
		int sg_sum = 0;
		for(int i = 1;i <= n;i++){
			if(vis[i]==0){
				dfs(i,0);
				sg_sum ^= sg[i];
			}
		}
		if(sg_sum==0) cout<<"Bob\n";
		else cout<<"Alice\n";
		for(int i = 1;i <= n;i++){
			e[i].clear();
			sg[i] = x[i] = vis[i] = 0;
		}
	}
}
```

# 另解
想要支持异或操作还有一个方法就是为 01Trie 开一个全局的 $tag$，每次访问时现场计算这一位实际的左儿子和右儿子是否应该反转。

但是合并函数不同，需要用暴力地将所有值插入另一个 01Trie 中，用启发式合并可以做到 $O(n\log^2n)$，本蒟蒻因为常数太大没卡过，所以不贴代码了。
