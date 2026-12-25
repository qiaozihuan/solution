死因：认为 $s_i$ 的每个位置在 ACAM 上都有贡献。

该复习一下 ACAM 了。

多模匹配，有两种思路：ACAM 和 SA(M)。

考虑 SA，可以将问题转化为：

- 给定一个长为 $O(L)$ 的序列，每个位置有一个值和一个颜色，颜色范围为 $[1,n]$，多次询问一个区间 $[l,r]$，记 $sum_x$ 表示区间内颜色为 $x$ 的位置的值的和，求 $sum$ 序列的第 $k$ 大。

这个东西的信息量是平方的，问了 GPT 得知复杂度下界为 $O(n^{1+\epsilon})$，所以这个做法似了。

考虑 ACAM，如果用 $S$ 建立 ACAM，会转化为和上述问题类似的问题，这里不再赘述。

用 $s_i$ 建立 ACAM，记 $p_i$ 表示 $s_i$ 的**结束位置**，把 $S$ 在 ACAM 上跑一遍得到点集 $T$，$s_i$ 在 $S$ 中出现，当且仅当存在 $x\in T$，$x\in \text{subtree}(p_i)$。这样，每个 $s_i$ 提供的有用位置**恰好是 $1$ 个**，比上面的问题优美很多，而且信息量是对的。

对 fail 树树剖，对 $T$ 上每个点实现到根链加，可以将问题转化为：

- 维护一个序列，每个位置有一个值 $v_i$ 和一个值 $t_i$，实现区间 $t_i$ 加，全局求 $v_i\times t_i$ 的第 $k$ 大，询问在查询后。

先二分答案，转化问求 $v_i\times t_i\geq mid$ 的位置个数，由于区间加一共 $O(|S|\log S)$ 次，因此不同的 $t$ 一共 $O(|S|\log S)$ 个，之后对一段相同的 $t$，用主席树查 $v_i\geq \lceil \frac{mid}{t} \rceil$ 的个数即可，维护到根连主席树，每次二分有 $O(|S|\log S)$ 次主席树查询，一共三 $\log$，无法通过。

你发现你学树剖学傻了，重新分析 $T$ 的到根连加法，发现 $T$ 的点构成一颗虚树，虚树上只有 $O(|S|)$ 条边，于是复杂度双 $\log$，因为 $v\leq 10^3$，不用担心主席树常数和空间问题，做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int V=1e3;
int n,m,v[100005];
struct node{
	int ls,rs,sum;
}t[6400005];int tot;
int clone(int p){
	t[++tot]=t[p];
	return tot;
}
void pushup(int p){
	t[p].sum=t[t[p].ls].sum+t[t[p].rs].sum;
}
int modify(int p,int l,int r,int pos,int val){
	p=clone(p);
	if(l==r){
		t[p].sum++;
		return p;
	}
	int mid=(l+r)/2;
	if(mid>=pos) t[p].ls=modify(t[p].ls,l,mid,pos,val);
	else t[p].rs=modify(t[p].rs,mid+1,r,pos,val);
	pushup(p);
	return p; 
}
int query(int p,int l,int r,int L,int R){
	if(L<=l&&r<=R) return t[p].sum;
	int mid=(l+r)/2,res=0;
	if(mid>=L) res+=query(t[p].ls,l,mid,L,R);
	if(mid<R) res+=query(t[p].rs,mid+1,r,L,R);
	return res;
}
struct SGT{
	int rt;
	void add(int p){
		rt=modify(rt,1,V,p,1);
	}
	int qry(int lim){
		if(lim<=V) return query(rt,1,V,lim,V);
		else return 0;
	}
};
struct ACAM{
	int ch[1000005][4],tot=1;
	int fail[1000005],f[1000005][21],dep[1000005],dfn[1000005],dfnt=0;
	vector<int> p[1000005],V[1000005],G[1000005];
	void insert(string s,int id){
		int now=1;
		for(int i:s){
			if(!ch[now][i-'a']) ch[now][i-'a']=++tot;
			now=ch[now][i-'a'];
		}
		p[now].push_back(id);
	}
	void getFail(){
		queue<int> Q;
		for(int i=1;i<=tot;i++) fail[i]=1;
		for(int i=0;i<4;i++){
			if(ch[1][i]) Q.push(ch[1][i]); 
		}
		while(!Q.empty()){
			int u=Q.front();
			Q.pop();
			for(int v=0;v<4;v++){
				if(ch[u][v]){
					fail[ch[u][v]]=ch[fail[u]][v];
					Q.push(ch[u][v]);
				}else{
					ch[u][v]=ch[fail[u]][v];
				}
			}
		}
		for(int i=2;i<=tot;i++){
			V[fail[i]].push_back(i);
		}
	}
	SGT sgt[1000005];
	void dfs(int u,int fa){
		dfn[u]=++dfnt;
		dep[u]=dep[fa]+1;
		f[u][0]=fa;
		if(u!=1){
			sgt[u].rt=sgt[fa].rt;
			for(int i:p[u]) sgt[u].add(v[i]);
		}
		for(int v:V[u]){
			dfs(v,u);
		} 
	}
	void init(){
		for(int j=1;j<=20;j++){
			for(int i=1;i<=tot;i++){
				f[i][j]=f[f[i][j-1]][j-1];
			}
		}
	}
	int lca(int u,int v){
		if(u==v) return u;
		if(dep[u]<dep[v]) swap(u,v);
		for(int j=20;j>=0;j--){
			if(dep[f[u][j]]>=dep[v]) u=f[u][j];
		}
		if(u==v) return u;
		for(int j=20;j>=0;j--){
			if(f[u][j]!=f[v][j]) u=f[u][j],v=f[v][j];
		}
		return f[u][0];
	}
	vector<int> run(string s){
		vector<int> T;
		int now=1;
		T.push_back(now);
		for(int i:s){
			now=ch[now][i-'a'];
			T.push_back(now);
		}
		return T;
	}
	set<int> Tmp;
	int vis[1000005];
	int tmp[1000005];
	void con(int u,int v){
		Tmp.insert(u),Tmp.insert(v);
		G[u].push_back(v);
		G[v].push_back(u);
	}
	void build_vtree(vector<int> T){
		for(int i:Tmp) G[i].clear(),vis[i]=sz[i]=0;
		Tmp.clear();
		for(int i:T) vis[i]++;
		sort(T.begin(),T.end(),[&](int x,int y){
			return dfn[x]<dfn[y];
		});
		int len=0;
		tmp[++len]=T[0];
		for(int i=1;i<(int)T.size();i++){
			tmp[++len]=lca(T[i-1],T[i]);
			tmp[++len]=T[i];
		}
		sort(tmp+1,tmp+1+len,[&](int x,int y){
			return dfn[x]<dfn[y];
		});
		len=unique(tmp+1,tmp+1+len)-tmp-1;
		for(int i=1;i<len;i++){
			int l=lca(tmp[i],tmp[i+1]);
			con(l,tmp[i+1]);
		}
	}
	int sz[1000005];
	int calc(int u,int fa,int mid){
		sz[u]=vis[u];
		int res=0;
		for(int v:G[u]){
			if(v==fa) continue;
			res+=calc(v,u,mid);
			sz[u]+=sz[v];
			if(!sz[v]) continue;
			int lim=(mid+sz[v]-1)/sz[v];
			res+=sgt[v].qry(lim)-sgt[u].qry(lim);
		}
		return res;
	}
	int solve(vector<int> T,int k){
		build_vtree(T);
		int l=0,r=1e9,ans=0;
		while(l<=r){
			int mid=(l+r)/2;
			if(calc(1,1,mid)>=k){
				ans=mid;
				l=mid+1;
			}else r=mid-1;
		}
		return ans;
	}
}acam;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	acam.tot=1;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s>>v[i];
		acam.insert(s,i);
	}
	acam.getFail();
	acam.dfs(1,1);
	acam.init();
	for(int i=1;i<=m;i++){
		int k;
		string S;
		cin>>S>>k;
		vector<int> T=acam.run(S);
		cout<<acam.solve(T,k)<<"\n";
	}
}
```
