提供一个很简单的做法。

令 $a_i$ 表示节点 $i$ 到根路径异或和。

注意到，对于一个节点 $u$，如果其向上连了两条权值最高位一样的边 $(u,v_1),(u,v_2)$，不妨将其权值设为 $w_1,w_2$，那么我们可以直接舍弃掉边权较大的那条。因为此时 $w_1\oplus w_2<\min(w_1,w_2)$，且 $v_1,v_2$ 构成祖先后代关系，可以直接用边 $(v_1,v_2)$ 替代。

因此，每个节点只会向上连 $O(\log V)$ 条边，总有效边数即为 $O(N\log V)$ 条。直接找到最小生成树并建出 Kruskal 重构树即可。找有效边可以在 DFS 时使用 Trie 树维护当前节点所有祖先的 $a_i$，以每条边 $O(\log V)$ 的代价找到所有边。

时间复杂度 $O(N\log^2 V+Q\log V)$，空间复杂度线性。

```cpp
#include<bits/stdc++.h>

using namespace std;

const int N=1e5+9;
const int S=(1<<20)+9;
const int B=20;

int cnt[S<<1];
inline void PushUp(int x){cnt[x]=cnt[x<<1]+cnt[x<<1|1];}
inline void Insert(int x,int d,int p,int k){
	if(!~d) return cnt[x]+=k,void();
	Insert(x<<1|(p>>d&1),d-1,p,k);
	PushUp(x);
}
inline int Query(int x,int d,int p,int k){
	if(!cnt[x]) return -1;
	if(!~d) return x-(1<<B);
	if(cnt[x<<1|(p>>d&1)]&&d!=k) return Query(x<<1|(p>>d&1),d-1,p,k);
	else return Query(x<<1|!(p>>d&1),d-1,p,k);
}

int s[N];
vector<int> e[N],pos[S];
vector<array<int,2>> edge[S];
inline void DFS(int x){
	for(int i=-1;i<B;i++){
		int v=Query(1,B-1,s[x],i);
		if(~v&&(v^s[x])<(1<<i+1)){
			edge[v^s[x]].push_back({x,pos[v].back()});
		}
	}

	Insert(1,B-1,s[x],1);
	pos[s[x]].push_back(x);
	for(int y:e[x]) DFS(y);
	Insert(1,B-1,s[x],-1);
	pos[s[x]].pop_back();
}

int fa[N],siz[N],tag[N];
inline int Find(int x){return fa[x]==x?x:Find(fa[x]);}
inline void Merge(int x,int y,int t){
	x=Find(x),y=Find(y);
	if(x==y) return ;
	if(siz[x]<siz[y]) swap(x,y);
	fa[y]=x;
	tag[y]=t;
	siz[x]+=siz[y];
}

void init(int n,vector<int> p,vector<int> w){
	for(int i=1;i<n;i++){
		e[p[i]].push_back(i);
		s[i]=s[p[i]]^w[i];
	}

	DFS(0);
	for(int i=0;i<n;i++) fa[i]=i,siz[i]=1;
	for(int i=0;i<(1<<B);i++){
		for(auto p:edge[i]) Merge(p[0],p[1],i);
	}
}
int minimum_energy(int u,int v){
	int du=0,dv=0,ans=0;
	for(int x=u;fa[x]!=x;x=fa[x]) du++;
	for(int x=v;fa[x]!=x;x=fa[x]) dv++;
	
	if(du<dv) swap(u,v),swap(du,dv);
	for(int i=1;i<=du-dv;i++){
		ans=max(ans,tag[u]);
		u=fa[u];
	}
	while(u!=v){
		ans=max(ans,max(tag[u],tag[v]));
		u=fa[u];
		v=fa[v];
	}

	return ans;
}
```
