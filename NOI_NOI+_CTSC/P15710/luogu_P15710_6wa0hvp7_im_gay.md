这道题翻译有点太诡异了。由于操作 1 是不限次数的，所以我们只关心**绿色石子的个数** $G$；一个树 $\mathcal T$ 是双子树，当且仅当 $G$ 恰好是某个子树的大小。

设 $\mathcal S(\mathcal T)$ 为树 $\mathcal T$ 中所有可能通过断开一条边产生的子连通分量的大小集合，注意 $0,N \in \mathcal S(\mathcal T)$。

> 怎么求解呢？直接 dfs 一遍，有 $\mathcal S(\mathcal T) = \{\text{siz}(u)\} \cup \{N-\text{siz}(u)\} \cup \{0,N\}$。容易发现这个集合大小是 $\mathcal O(N)$ 的。

如果只要求断开**之前**是双子树，那我们直接计算 $\sum\limits_{K \in \mathcal S(\mathcal T)} \binom{N}{K}$ 即可，但是这样并不能保证断开**之后**也是双子树。我们需要减去不合法方案数。

---

设 $\mathcal D_k$ 为原树 $\mathcal T$ 中大小为 $k$ 的连通分量（通过断开至多一条边产生）的集合。显然 $|D_k| >0 \iff k \in \mathcal S(\mathcal T)$。

> **定理 1**：若 $|\mathcal D_k| \ge 2$，则状态合法。

设 $C_1,C_2 \in \mathcal D_k$（其中 $C_1,C_2$ 不同），我们发现 $(C_1 \setminus C_2)$ 和 $(C_2 \setminus C_1)$ 两个集合中至少有一个存在叶子结点。

> 证明可以[看这里](https://www.luogu.com.cn/paste/6k6p2nza)，因为篇幅关系不放在正文里。

设 $v \in (C_1 \setminus C_2)$ 是一个叶子结点。我们割去 $v$ 唯一相连的那条边。

+ 如果 $v$ 是蓝色

那么 $C_2$ 大小不变，仍为 $k$，剩余 $k$ 个绿色，仍合法。

+ 如果 $v$ 是绿色

那么 $C_1$ 大小减小，变为 $k-1$，剩余 $k-1$ 个绿色，仍合法。

> **定理 2**：不合法方案只存在于 $|\mathcal D_k| =1$，且叶子颜色被唯一固定。

如果全树只有一个大小为 $k$ 的连通分量，记为 $C$。要想让所有的叶子节点 $v$ 都无法满足条件：

+ 对于 $C$ 内部的叶子 $v_0$：

**必须染成蓝色**。因为如果染成绿色，$C$ 移除它就会变成 $k-1$，条件就满足了。

此外，$v_0$ 不能位于任何 $k+1$ 大小的连通分量中，否则割掉它，条件仍满足。

+ 对于 $C$ 外部的叶子：

**必须染成绿色**。因为如果染成蓝色，$C$ 不受影响依然是 $k$，条件也满足了。

此外，$v_1$ 必须位于所有 $k-1$ 大小的连通分量中，否则割掉它，条件就满足了。

---

实际代码怎么处理呢？我们把叶子结点按照 dfs 序排序，每个连通分量对应的叶子结点集合可以映射到 $[L,R]$ 或 $[1,L-1] \cup [R+1,N]$ 这样的区间。

转成区间上的问题我们似乎就更好操作了，只需要支持查找交集，合并集合等操作。代码复杂度 $\mathcal O(N \log N)$，瓶颈在于区间排序。

- 主播主播，这道题性质这么困难又是紫题，代码一定很好写吧？！
- 呵呵。

```cpp
#include<bits/stdc++.h>
#define pb push_back
#define int long long
using namespace std;

const int N=100005,p=998244353;
int n,lfcnt,in[N],out[N],siz[N],fac[N],invfac[N];
vector<int>e[N];
bitset<N>lf,S;

struct node{int l,r;bool operator<(const node&rhs)const{return (l^rhs.l)?l<rhs.l:r<rhs.r;};};
struct blk{vector<node>ivs;};
vector<node>merg[N];
vector<blk>C[N];

int qp(int a,int b){
	int ret=1;
	for(;b;b>>=1,(a*=a)%=p)
		if(b&1)(ret*=a)%=p;
	return ret;
}

void init(int n){
	fac[0]=fac[1]=invfac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%p;
	invfac[n]=qp(fac[n],p-2);
	for(int i=n-1;i;i--)invfac[i]=invfac[i+1]*(i+1)%p;
}

int binom(int n,int m){
	if(n<m||m<0)return 0;
	return fac[n]*invfac[m]%p*invfac[n-m]%p;
}

void dfs(int u,int f){
	if(lf[u])in[u]=out[u]=++lfcnt;
	else in[u]=lfcnt+1;
	siz[u]=1;
	for(int v:e[u])if(v!=f){
		dfs(v,u);
		siz[u]+=siz[v];
	}
	if(!lf[u])out[u]=lfcnt;
}

bool overlap(const vector<node>&A,const vector<node>&B){
	int i=0,j=0;
	while(i<A.size()&&j<B.size()){
		if(max(A[i].l,B[j].l)<=min(A[i].r,B[j].r))return 1;
		if(A[i].r<B[j].r)i++;else j++;
	}
	return 0;
}

signed main(){
	cin.tie(0)->sync_with_stdio(false);
	cin>>n;init(n);
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	for(int i=1;i<=n;i++)
		if(e[i].size()==1)lf[i]=1;
	dfs(1,0);
	for(int u=1;u<=n;u++)for(int v:e[u])if(siz[v]<siz[u]){
		blk c1,c2;
		c1.ivs.pb({in[v],out[v]});
		if(in[v]>1)c2.ivs.pb({1,in[v]-1});
		if(out[v]<lfcnt)c2.ivs.pb({out[v]+1,lfcnt});
		C[siz[v]].pb(c1);
		C[n-siz[v]].pb(c2);
	}
	S[0]=S[n]=1;
	for(int i=1;i<n;i++){
		if(!C[i].empty())S[i]=1;
		vector<node>all;
		for(auto&c:C[i])
			for(auto&iv:c.ivs)all.push_back(iv);
		if(!all.empty()){
			sort(all.begin(),all.end());
			node cur=all[0];
			for(int j=1;j<all.size();j++)
				if(all[j].l<=cur.r+1)cur.r=max(cur.r,all[j].r);
				else{merg[i].pb(cur);cur=all[j];}
			merg[i].pb(cur);
		}
	}
	int tot=0,ans=0;
	for(int i=0;i<=n;i++)if(S[i])
		(tot+=binom(n,i))%=p;
	for(int G=1;G<n;G++){
		if(!S[G]||C[G].size()>1)continue;
		blk e=C[G][0];
		vector<node>rev;
		int lst=1;
		for(auto&iv:e.ivs){
			if(iv.l>lst)rev.pb({lst,iv.l-1});
			lst=iv.r+1;
		}
		if(lst<=lfcnt)rev.pb({lst,lfcnt});
		if(!overlap(merg[n-G+1],rev)&&
		   !overlap(merg[G+1],e.ivs)){
			int L1=0;
			for(auto&iv:rev)L1+=iv.r-iv.l+1;
			int R=G-L1,n0n=n-lfcnt;
			if(R>=0&&R<=n0n)(ans+=binom(n0n,R))%=p;
		}
	}
	cout<<(tot-ans+p)%p;
}
```

具体分析一下我的代码在 `overlap` 中为什么没有退化。注意到 `e` 和 `rev` 的大小都是常数，而每个 `merg[i]` 只会被调用 $2$ 遍，加之我 `overlap(A,B)` 的复杂度为 $\mathcal O(|A|+|B|)$，所以这部分复杂度也是均摊 $\mathcal O(N)$ 的好吧。
