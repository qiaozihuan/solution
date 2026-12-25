# Solution

不会分块 /ll

对于每个点 $x$，和它相对顺序可能发生变化的点都和 $x$ 有祖先关系，难以处理的是 $x$ 的祖先。

假设 $y$ 是 $x$ 的一个祖先。如果 $x$ 在 $y$ 的左子树中，只有 $o_y = -1$ 才能产生贡献；如果 $x$ 在 $y$ 的右子树中，只有 $o_y = -1 / 0$ 才能产生贡献。

分开考虑这两种情况，把 $o_y$ 直接分成“合法”与“非法”两种情况，操作只有区间覆盖乘“合法”或者“非法”。

考虑对区间进行分块。块内，可以计算如果整块都被覆盖乘合法那么对每个点的贡献分别是多少。

对于区间覆盖中的整块，我们称他们是有序的；对于散块，我们称他们是无序的。我们可以对于每个有序块，预处理它如果全部操作会对 $1$ 到 $n$ 每个点产生多少影响。

考虑区间赋值操作。在整块赋值的时候，如果原来是有序的，直接修改 tag，否则**暴力消除内部所有数的影响**并且将其变为有序的。处理散块的时候，先 `push_down` 变成无序的，然后暴力对其中每个点修改结果。

首先，根据势能分析，无序的块一共会增加 $O(q)$ 个，而每次减少一个只会有 $O(\sqrt n)$ 的复杂度，所以暴力把无序块变为有序的复杂度正确！

发现我们会有 $O(q \sqrt n)$ 次区间加减操作。这个也可以使用值域分块实现 $O(1)$ 区间加减，$O(\sqrt n)$ 查询。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10;
int n,q,k,B=320,bel[MAXN],L[MAXN],R[MAXN];
int op[MAXN],tag[MAXN/320+5],impact[MAXN/320+5][2][MAXN];
namespace Z {
	int pre_in[MAXN],pre_out[MAXN];
	void update(int u,int v) {
		int id=bel[u];
		pre_in[id]+=v,pre_out[u]+=v;
		return ;	
	}
	int query(int u) {
		int ans=0;
		ffor(j,1,bel[u]-1) ans+=pre_in[j];
		ffor(j,L[bel[u]],u) ans+=pre_out[j];
		return ans;	
	}
	void add(int l,int r,int val) {
		return update(l,val),update(r+1,-val),void();
	}
};
int rt,tot,dfn[MAXN],ls[MAXN],rs[MAXN],sze[MAXN],flg[MAXN],ori[MAXN];
void dfs(int u) {
	sze[u]=1,dfn[u]=++tot;
	if(ls[u]) dfs(ls[u]),sze[u]+=sze[ls[u]];
	ori[rs[u]]+=sze[ls[u]];
	if(rs[u]) dfs(rs[u]),sze[u]+=sze[rs[u]];
	return ;
}
void DFS(int u) {
	ori[ls[u]]+=ori[u],ori[rs[u]]+=ori[u];
	if(ls[u]) DFS(ls[u]);
	if(rs[u]) DFS(rs[u]);
	return ;	
}
int calc_col(int u) {
	if(tag[bel[u]]!=114514) return tag[bel[u]];
	return op[u];	
}
void push_down(int id) {
	if(tag[id]==114514) return ;
	ffor(u,L[id],R[id]) {
		op[u]=tag[id];	
		if(op[u]==-1) {
			if(ls[u]) Z::add(dfn[ls[u]],dfn[ls[u]]+sze[ls[u]]-1,1);
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,1);
		}
		else if(op[u]==0) {
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,1);
		}
	}
	tag[id]=114514;
	return ;
}
void push_up(int id) {
	if(tag[id]!=114514) return ;
	ffor(u,L[id],R[id]) {
		if(op[u]==-1) {
			if(ls[u]) Z::add(dfn[ls[u]],dfn[ls[u]]+sze[ls[u]]-1,-1);
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,-1);
		}
		else if(op[u]==0) {
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,-1);
		}
	}
	return ;
}
int query_block(int id,int u) {
	if(tag[id]==-1) return impact[id][0][dfn[u]];
	if(tag[id]==0) return impact[id][1][dfn[u]];
	return 0;
}
void update_block(int id,int col) {
	push_up(id),tag[id]=col;
	return ;	
}
void update_point(int l,int r,int col) {
	push_down(bel[l]);
	ffor(u,l,r) {
		if(op[u]==-1) {
			if(ls[u]) Z::add(dfn[ls[u]],dfn[ls[u]]+sze[ls[u]]-1,-1);
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,-1);
		}
		else if(op[u]==0) {
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,-1);
		}
		op[u]=col;
		if(op[u]==-1) {
			if(ls[u]) Z::add(dfn[ls[u]],dfn[ls[u]]+sze[ls[u]]-1,1);
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,1);
		}
		else if(op[u]==0) {
			if(rs[u]) Z::add(dfn[rs[u]],dfn[rs[u]]+sze[rs[u]]-1,1);
		}
	}
	return ;
}
void update(int l,int r,int col) {
	if(bel[l]==bel[r]) return update_point(l,r,col),void();
	update_point(l,R[bel[l]],col),update_point(L[bel[r]],r,col);
	ffor(id,bel[l]+1,bel[r]-1) update_block(id,col);
	return ;
}
int query(int u) {
	int ans=ori[u]+1;
	ffor(i,1,k) ans+=query_block(i,u);
	int col=calc_col(u);
	if(col==0) ans+=sze[ls[u]];
	else if(col==1) ans+=sze[ls[u]]+sze[rs[u]];
	return ans+Z::query(dfn[u]);
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q,k=(n-1)/B+1;
	ffor(i,1,k) L[i]=R[i-1]+1,R[i]=i*B;
	R[k]=min(R[k],n);
	ffor(i,1,k) ffor(j,L[i],R[i]) bel[j]=i;
	ffor(i,1,n) cin>>ls[i]>>rs[i],flg[ls[i]]=flg[rs[i]]=1;
	ffor(i,1,n) if(!flg[i]) rt=i;
	dfs(rt),DFS(rt);
	memset(tag,-1,sizeof(tag));
	//tag 如果是 114514 就说明寄了
	ffor(id,1,k) {
		ffor(j,L[id],R[id]) {
			int u=j;
			if(ls[u]) impact[id][0][dfn[ls[u]]]++,impact[id][0][dfn[ls[u]]+sze[ls[u]]]--;
			if(rs[u]) impact[id][0][dfn[rs[u]]]++,impact[id][0][dfn[rs[u]]+sze[rs[u]]]--,impact[id][1][dfn[rs[u]]]++,impact[id][1][dfn[rs[u]]+sze[rs[u]]]--;
		}
		ffor(j,1,n) impact[id][0][j]+=impact[id][0][j-1],impact[id][1][j]+=impact[id][1][j-1];
	}
	ffor(i,1,q) {
		int op;
		cin>>op;
		if(op==1) {
			int l,r,col;
			cin>>l>>r>>col,update(l,r,col);
		}
		else {
			int u;
			cin>>u;
			cout<<query(u)<<'\n';	
		}
	}
	return 0;
}
```
