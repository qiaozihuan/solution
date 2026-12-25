先考虑什么时候两个区间会得到相同的连通子树。

若 $l$ 在 $f(l,r)$ 中不是叶子，那么删去编号为 $l$ 的点后，剩余点的最小连通子树仍会经过 $l$，因此

$$
f(l,r)=f(l+1,r).
$$

右端点也有相同的结论。于是，任意区间都可以不断删除不是叶子的端点，直到左右端点均为叶子。称最后得到的区间为极小区间。

对于一棵已经确定的连通子树，其极小区间也是唯一的：左右端点分别是所有叶子中的最小编号和最大编号。因此，不同连通子树的数量正好等于极小区间的数量。

定义 $s_i$ 为最大的 $x$，使得 $i$ 在 $f(i,x)$ 中仍是叶子；定义 $t_i$ 为最小的 $x$，使得 $i$ 在 $f(x,i)$ 中仍是叶子。

区间 $[l,r]$ 为极小区间的充要条件是

$$
t_r\leq l\leq r\leq s_l.
$$

下面考虑如何求出 $s_i$。

删除点 $i$ 后，整棵树会分成若干连通块。构造 $f(i,x)$ 时，若编号属于 $[i+1,x]$ 的点全部位于同一个连通块，那么 $i$ 只需要向一个方向连接，因此仍是叶子。若这些点涉及至少两个连通块，$i$ 的度数就会达到 $2$。

对删除 $i$ 后的每个连通块，取其中最小的、且大于 $i$ 的编号。设这些编号的次小值为 $v$。当右端点移动到 $v$ 时，第二个连通块第一次出现，所以 $s_i=v-1$。

如果不存在次小值，则可以一直延伸到 $n$，即 $s_i=n$。

将树任意定根并求出 DFS 序。删除 $i$ 后，每个儿子方向的连通块都是一段子树区间，父亲方向则是 $i$ 的子树补集，可以拆成两个区间。

按照编号从大到小加入点，此时数据结构中恰好保存了所有编号大于当前点的节点。对每个删点连通块查询最小编号，再取次小值，就能得到全部 $s_i$。

所有节点的度数之和为 $2n-2$，所以枚举这些连通块的总次数是线性的。配合区间最值查询，这部分复杂度为 $O(n\log n)$。

求 $t_i$ 的过程与之对称。按照编号从小到大加入点，查询每个删点连通块中的最大编号。若次大值为 $v$，则 $
t_i=v+1$，若不存在次大值，则 $t_i=1$。

得到 $s,t$ 后，询问 $[L,R]$ 等价于统计满足下列条件的数对：

$$
L\le t_r\le l\le r\leq s_l\le R,
$$

从大到小扫描左端点 $l$。对于固定的右端点 $r$，它只会在下面这段扫描范围内合法：

$$
t_r\le l\le r.
$$

因此，可以动态维护当前合法的右端点。处理到 $l$ 时，位于 $[l,s_l]$ 内的所有合法位置都会产生一个新的极小区间。

这些位置不能逐一枚举，需要用线段树批量维护。线段树同时记录每段中合法位置的数量，以及这些位置已经积累的历史贡献。一次区间更新只给其中当前合法的位置增加贡献；某个位置失效后，不再接受后续更新，但以前产生的贡献仍然保留。

将询问按照左端点离线。扫描到 $L$ 时，所有左端点不小于 $L$ 的极小区间均已加入。此时统计右端点位于 $[L,R]$ 内的历史贡献，即为询问答案。

预处理和询问都只需要线段树上的单点修改、区间更新与区间查询，总时间复杂度为 $O((n+q)\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(x,y,z) for(int x=y;x<=z;x++)
#define per(x,y,z) for(int x=y;x>=z;x--)
#define pii pair<int,int>
#define fir first
#define sec second
const int N=5e5+7;
inline int read(){
	int w=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9') w=w*10+c-'0',c=getchar();
	return w*f;
}
inline void write(int x){
	if(x<0) putchar('-'),x=-x;
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
vector<int> e[N];
int n,q,dfn[N],sz[N],fa[N],timer;
void dfs(int u,int f){
	fa[u]=f;
	sz[u]++;
	dfn[u]=++timer;
	for(auto v:e[u]){
		if(v==f) continue;
		dfs(v,u);
		sz[u]+=sz[v];
	}
}
struct SGT{
#define ls (p<<1)
#define rs (p<<1|1)
#define mid (l+r>>1)
	int mx[N<<2],mn[N<<2];
	void pushup(int p){
		mx[p]=max(mx[ls],mx[rs]);
		mn[p]=min(mn[ls],mn[rs]);
	}
	void build(int p,int l,int r){
		mx[p]=0,mn[p]=n+1;
		if(l==r) return;
		build(ls,l,mid);
		build(rs,mid+1,r);
	}
	void update(int p,int l,int r,int pos,int v){
		if(l==r){
			mx[p]=mn[p]=v;
			return;
		}
		if(pos<=mid) update(ls,l,mid,pos,v);
		else update(rs,mid+1,r,pos,v);
		pushup(p);
	}
	int querymx(int p,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return mx[p];
		int ret=0;
		if(ql<=mid) ret=max(ret,querymx(ls,l,mid,ql,qr));
		if(qr>mid) ret=max(ret,querymx(rs,mid+1,r,ql,qr));
		return ret;
	}
	int querymn(int p,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return mn[p];
		int ret=n+1;
		if(ql<=mid) ret=min(ret,querymn(ls,l,mid,ql,qr));
		if(qr>mid) ret=min(ret,querymn(rs,mid+1,r,ql,qr));
		return ret;
	}
}sgt1;
struct SGT2{
	int sum[N<<2],lzy[N<<2],cnt[N<<2];
	void pushup(int p){
		sum[p]=sum[ls]+sum[rs];
		cnt[p]=cnt[ls]+cnt[rs];
	}
	void pushdown(int p,int l,int r){
		if(lzy[p]==0) return;
		sum[ls]+=cnt[ls]*lzy[p];
		sum[rs]+=cnt[rs]*lzy[p];
		lzy[ls]+=lzy[p];
		lzy[rs]+=lzy[p];
		lzy[p]=0;
	}
	void covp(int p,int l,int r,int pos,int v){
		if(l==r){
			cnt[p]+=v;
			return;
		}
		pushdown(p,l,r);
		if(pos<=mid) covp(ls,l,mid,pos,v);
		else covp(rs,mid+1,r,pos,v);
		pushup(p);
	}
	void update(int p,int l,int r,int ql,int qr,int v){
		if(ql<=l&&r<=qr){
			sum[p]+=cnt[p]*v;
			lzy[p]+=v;
			return;
		}
		pushdown(p,l,r);
		if(ql<=mid) update(ls,l,mid,ql,qr,v);
		if(qr>mid) update(rs,mid+1,r,ql,qr,v);
		pushup(p);
	}
	int query(int p,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return sum[p];
		pushdown(p,l,r);
		int ret=0;
		if(ql<=mid) ret+=query(ls,l,mid,ql,qr);
		if(qr>mid) ret+=query(rs,mid+1,r,ql,qr);
		return ret;
	}
}sgt2;
#undef ls
#undef rs
#undef mid
int s[N],t[N];
vector<int> vec[N];
vector< pair<int,int> > Q[N];
vector<pii> updr[N];
int ANS[N];
signed main()
{
//	freopen("unearthed10.in","r",stdin);
//	freopen("unearthed.out","w",stdout);
	n=read(),q=read();
	rep(i,1,n-1){
		int u=read(),v=read();
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1,0);
	sgt1.build(1,1,n);
	per(i,n,1){
		vector<int> clt;
		for(auto v:e[i]){
			if(v==fa[i]) continue;
			int vt=sgt1.querymn(1,1,n,dfn[v],dfn[v]+sz[v]-1);
			if(vt==n+1) continue;
			clt.push_back(vt);
		}
		int vt=n+1;
		if(i!=1) vt=min(vt,sgt1.querymn(1,1,n,1,dfn[i]-1));
		if(dfn[i]+sz[i]-1<n) vt=min(vt,sgt1.querymn(1,1,n,dfn[i]+sz[i],n));
		if(vt!=n+1) clt.push_back(vt);
		sort(clt.begin(),clt.end());
		if(clt.size()<2){
			s[i]=n;
		}
		else{
			s[i]=clt[1]-1;
		}
		sgt1.update(1,1,n,dfn[i],i);
	}
	sgt1.build(1,1,n);
	rep(i,1,n){
		vector<int> clt;
		for(auto v:e[i]){
			if(v==fa[i]) continue;
			int vt=sgt1.querymx(1,1,n,dfn[v],dfn[v]+sz[v]-1);
			if(vt==0) continue;
			clt.push_back(vt);
		}
		int vt=0;
		if(i!=1) vt=max(vt,sgt1.querymx(1,1,n,1,dfn[i]-1));
		if(dfn[i]+sz[i]-1<timer) vt=max(vt,sgt1.querymx(1,1,n,dfn[i]+sz[i],n));
		if(vt!=0) clt.push_back(vt);
		sort(clt.begin(),clt.end());
		reverse(clt.begin(),clt.end());
		if(clt.size()<2){
			t[i]=1;
		}
		else{
			t[i]=clt[1]+1;
		}
		sgt1.update(1,1,n,dfn[i],i);
	}
	rep(qid,1,q){
		int l=read(),r=read();
		Q[l].push_back({r,qid});
	}
	rep(i,1,n) updr[t[i]-1].push_back({i,-1});
	rep(i,1,n) updr[i].push_back({i,1});
	per(l,n,1){
//		cout<<"l="<<l<<"\n";
		for(auto tmp:updr[l]){
			int v=tmp.fir,sgn=tmp.sec;
//			cout<<"v="<<v<<" sgn="<<sgn<<"\n";
			sgt2.covp(1,1,n,v,sgn);
		}
//		cout<<"l="<<l<<" s="<<s[l]<<"\n";
		sgt2.update(1,1,n,l,s[l],1);
		for(auto tmp:Q[l]){
			int r=tmp.fir,id=tmp.sec;
			ANS[id]=sgt2.query(1,1,n,l,r);
		}
	}
	rep(qid,1,q){
		write(ANS[qid]);
		puts("");
	}
	return 0;
}
```
