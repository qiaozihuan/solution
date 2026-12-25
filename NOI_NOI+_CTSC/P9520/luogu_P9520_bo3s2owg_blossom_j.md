结论：
- 如果 $A$ 的起点在 $B$ 的路径上，那么$A$ 必须先于 $B$ 走。
- 如果 $A$ 的终点在 $B$ 的路径上，那么$B$ 必须先于 $A$ 走。

那么将 $A$ 必须先于 $B$ 走表示为 $A$ 向 $B$ 连边，那么就看这个图有没有拓扑序，拓扑排序判一下即可。

我们首先将原图的树复制两棵 $S,T$，树 $S$ 儿子连向父亲，树 $T$ 父亲连向儿子（线段树优化建图）。用 $S_x,T_x$ 表示原图中点 $x$ 在这两棵树上的编号，还有连接两树的节点 $p_i(1 \leq i \leq m)$ 表示罪犯。 

对于第 $i$ 个罪犯的路径：

- 对于路径上的终点，$i$ 必须先于终点在这条路径上的人走，所以 $p_i$ 节点连向这些点在 $T$ 中的区间。
- 对于路径上的起点，这些点必须先于 $i$ 先走，所以 这些点在 $S$ 中的区间连向 $p_i$ 。

为了传递限制，还需对每个 $p_i$ 向 $S_{s_i}$ 连边（$s_i$ 为叶子节点编号，$p_i$ 为该节点上的起点）。

为了传递限制，还需对每个 $T_{t_i}$ 向 $p_i$ 连边（$t_i$ 为叶子节点编号，$p_i$ 为该节点上的终点）。

可以对原树树剖，边跳 $top$ 边建边。

```
#include<bits/stdc++.h>
using namespace std;
const int N=120005;
const int M=N*50;
int s[N],t[N];
int pi[N],du[M];
int head[N*2],ver[N*2],nex[N*2],tot=0;
void add(int x,int y){
	ver[++tot]=y,nex[tot]=head[x],head[x]=tot;
}
int head_t[M],ver_t[M],nex_t[M],tot_t=0;
void add_t(int x,int y){
	ver_t[++tot_t]=y,nex_t[tot_t]=head_t[x],head_t[x]=tot_t;
	du[y]++;
}
int fa[N],top[N],siz[N],d[N],son[N],id[N],tot_d=0;
int cnt_t,rt1,rt2;
void dfs1(int x,int f){
	fa[x]=f;
	siz[x]=1;
	d[x]=d[f]+1;
	for(int i=head[x];i;i=nex[i]){
		int y=ver[i];
		if(y==f) continue;
		dfs1(y,x);
		siz[x]+=siz[y];
		if(siz[son[x]]<siz[y]){
			son[x]=y;
		}
	}
}

void dfs2(int x,int tp){
	top[x]=tp;
	id[x]=++tot_d;
//	rk[tot_d]=x;
	if(son[x]) dfs2(son[x],tp);
	for(int i=head[x];i;i=nex[i]){
		int y=ver[i];
		if(y==fa[x]) continue;
		if(y!=son[x]) dfs2(y,y);
	}
}

struct Segment_tree{
	int l,r;
}tr[M];

int S[N],T[N];

void buildt(int &p,int l,int r){
	if(!p) p=++cnt_t;
	if(l==r){
		T[l]=p;
		return;
	}
	int mid=(l+r)/2;
	buildt(tr[p].l,l,mid);
	buildt(tr[p].r,mid+1,r);
	add_t(p,tr[p].l);
	add_t(p,tr[p].r);
}

void builds(int &p,int l,int r){
	if(!p) p=++cnt_t;
	if(l==r){
		S[l]=p;
		return;
	}
	int mid=(l+r)/2;
	builds(tr[p].l,l,mid);
	builds(tr[p].r,mid+1,r);
	add_t(tr[p].l,p);
	add_t(tr[p].r,p);
}

void changet(int p,int wh,int l,int r,int id){
	if(l==r){
		add_t(p,pi[id]);
		return;
	}
	int mid=(l+r)/2;
	if(wh<=mid) changet(tr[p].l,wh,l,mid,id);
	else changet(tr[p].r,wh,mid+1,r,id);
}

void changes(int p,int wh,int l,int r,int id){
	if(l==r){
		add_t(pi[id],p);
		return;
	}
	int mid=(l+r)/2;
	if(wh<=mid) changes(tr[p].l,wh,l,mid,id);
	else changes(tr[p].r,wh,mid+1,r,id);
}

void changet1(int p,int l,int r,int L,int R,int id){
	if(l>r) return;
	if(L>=l && R<=r){
		add_t(pi[id],p);
		return;
	}
	int mid=(L+R)/2;
	if(l<=mid) changet1(tr[p].l,l,r,L,mid,id);
	if(r>mid) changet1(tr[p].r,l,r,mid+1,R,id);
}

void changes1(int p,int l,int r,int L,int R,int id){
	if(l>r) return;
	if(L>=l && R<=r){
		add_t(p,pi[id]);
		return;
	}
	int mid=(L+R)/2;
	if(l<=mid) changes1(tr[p].l,l,r,L,mid,id);
	if(r>mid) changes1(tr[p].r,l,r,mid+1,R,id);
}

void workt(int x,int y,int op){
	int fx=top[x],fy=top[y];
	while(fx!=fy){
		if(d[fx]>d[fy]){
			int as=id[fx],bs=id[x];
			changet1(rt1,as,bs,1,tot_d,op);
			if(x==s[op]) changes1(rt2,as,bs-1,1,tot_d,op);
			else changes1(rt2,as,bs,1,tot_d,op);
			x=fa[fx],fx=top[x];
		}
		else{
			int as=id[fy],bs=id[y];
			if(y==t[op]) changet1(rt1,as,bs-1,1,tot_d,op);
			else changet1(rt1,as,bs,1,tot_d,op);
			changes1(rt2,as,bs,1,tot_d,op);
			y=fa[fy],fy=top[y];
		}
	}
	int as=id[x],bs=id[y];
	if(id[x]<id[y]){
		if(y==t[op]) bs--;
		changet1(rt1,id[x],bs,1,tot_d,op);
		if(x==s[op]) as++;
		changes1(rt2,as,id[y],1,tot_d,op);
	}
	else{
		if(y==t[op]) bs++;
		changet1(rt1,bs,id[x],1,tot_d,op);
		if(x==s[op]) as--;
		changes1(rt2,id[y],as,1,tot_d,op);
	}
}
queue<int> q;
void clear(int n,int m){
	for(int i=1;i<=cnt_t;i++) head_t[i]=du[i]=0;
	for(int i=1;i<=n;i++) head[i]=siz[i]=son[i]=fa[i]=top[i]=siz[i]=d[i]=id[i]=0;
	for(int i=1;i<=m;i++) pi[i]=s[i]=t[i]=0;
	for(int i=1;i<=cnt_t;i++){
		tr[i].l=tr[i].r=0;
	}
	tot=tot_t=tot_d=cnt_t=0;
	rt1=rt2=0;
}
signed main(){
//	freopen("prison.in","r",stdin);
//	freopen("prison.out","w",stdout);
	int pp;
	scanf("%d",&pp);
	while(pp--){
		int n;
		scanf("%d",&n);
		for(int i=1;i<n;i++){
			int x,y;
			scanf("%d%d",&x,&y);
			add(x,y),add(y,x);
		}
		dfs1(1,0);
		dfs2(1,0);
		cnt_t=0;
		buildt(rt1,1,tot_d);
		builds(rt2,1,tot_d);
		int m;
		scanf("%d",&m);
		for(int i=1;i<=m;i++){
			pi[i]=++cnt_t;
		}
		for(int i=1;i<=m;i++){
			scanf("%d%d",&s[i],&t[i]);
			changet(rt1,id[t[i]],1,tot_d,i);
			changes(rt2,id[s[i]],1,tot_d,i);
		}
		for(int i=1;i<=m;i++){
			workt(s[i],t[i],i);
		}
		for(int i=1;i<=cnt_t;i++){
			if(du[i]==0){
				q.push(i); 
			}
		}
		while(!q.empty()){
			int x=q.front();
			q.pop();
			for(int i=head_t[x];i;i=nex_t[i]){
				int y=ver_t[i];
				du[y]--;
				if(du[y]==0) q.push(y);
			}
		}
		int ans=0;
		for(int i=1;i<=m;i++){
			if(du[pi[i]]) {
				ans=1;
				break;
			}
		}
		if(ans==1) printf("No\n");
		else printf("Yes\n");
		clear(n,m);
	}
}
```
