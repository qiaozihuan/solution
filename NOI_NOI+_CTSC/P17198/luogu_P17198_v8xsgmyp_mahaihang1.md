假如对于每个询问 $(a_i,b_i)$，能够快速维护若干次后，走到的最大的区间 $(l_i,r_i)$ 使得无法再往左右扩展，称这样的 $(l_i,r_i)$ 为极大的。

那对于一个询问只需判断 $l_i \le c_i \land r_i \ge d_i$ 真假即可判断是否能够走到。

考虑极大的 $(l,r)$ 有什么性质，对于每个位置 $i$，维护以它为出发点的弹板中能到达的最左端位置 $x_i$ 和最右端位置 $y_i$，则 $(l,r)$ 为极大的等价于 $\displaystyle\min_{i=l}^r x_i = l \land \max_{i=l}^r y_i =r$。

对于任意两个满足 $l \le L \le r \le R$ 的极大区间 $(l,r)$ 和 $(L,R)$，显然也有 $\displaystyle\min_{i=L}^r x_i = L$ 和 $\displaystyle\min_{i=L}^r y_i = r$，因此 $(L,r)$ 也为一个极大的区间。因此 $(a_i,b_i)$ 对应的 $(l_i,r_i)$ 必然是包含它的极大区间中 $l$ 最大且 $r$ 最小的。

问题变成如何维护这样的极大区间，考虑倒着扫描 $r$，每次维护以 $r$ 为右端点的那些极大区间，并回答 $b_i=r$ 的那些询问。

首先要求不能使得 $r$ 往左走能跳到比 $r$ 大的地方，因此对于每个位置 $i$ 维护经过弹板能到达它的位置集合 $w_i$，设 $k= \displaystyle\cup_{i=r+1}^n w_i \cup \{1\}$ 中小于等于 $r$ 中的最大值，则首先要满足 $k \le l$ 的 $(l,r)$ 才可能为极大区间，这里可以用优先队列快速维护 $k$。

考虑 $(x_i,i]$ 这样一个区间，则位于其中的 $l$ 都能通过这个跳板走到 $x_i$，因此这个区间中的位置不能成为左端点，这样的关系可以使用并查集来维护。若先顺序维护整个情况，之后再倒序扫描 $r$ 时每次撤销 $(x_r,r]$ 中的合并操作，就可以快速维护出合法的 $l$ 节点。

当撤销 $(x_r,r]$ 中的并查集操作时，其中 $\ge k$ 的且为其集合的左端点的 $l$ 可与 $r$ 组成左端点，但是这样修改的位置并不是连续的，无法通过线段树快速维护。

考虑使用平衡树维护可行的左端点，每次撤销时，把那些被合并的集合的左端点加入平衡树，这样每次就是将平衡树上在 $[k,r]$ 中的位置的最小极大右端点设为 $r$，这是一个区间覆盖，可以快速维护。

对于一个询问 $(a_i,b_i)$ 还需要再平衡树上快速找到 $ \le a_i$ 中的最大的存在最小极大右端点的位置 $l_i$，其对应的右端点就是 $r_i$，这可以通过维护子树内右端点最大值来在平衡树上二分求解。

复杂度为 $O((n+q)\log n)$。

```cpp
#include <bits/stdc++.h>
#define pr pair<int,int>
#define fi first
#define se second
#define mp make_pair
using namespace std;
const int N=200010,M=500010;
int n,m,f[N],s[N],a[M],b[M],c[M],d[M],L[M],R[M],w[N],lim,minn[N],idx,rt;
mt19937 rnd(time(0));
vector <int> v[N],qr[N];
vector <pr> st[N];
priority_queue <int> q;
struct node{
	int l,r,v,k,id,s,tag,w;
}tr[N];
int new_node(int p,int v){
	tr[++idx]=(node){0,0,v,rnd()%INT_MAX,p,p,0,v};
	return idx;
}
void pushup(int p){
	tr[p].s=max(tr[p].id,tr[tr[p].r].id);
	tr[p].w=max(max(tr[tr[p].l].w,tr[tr[p].r].w),tr[p].v);
}
void up(int p,int v){
	if(!p) return;
	tr[p].v=tr[p].w=tr[p].tag=v;
}
void pushdown(int p){
	if(tr[p].tag) up(tr[p].l,tr[p].tag),up(tr[p].r,tr[p].tag);
	tr[p].tag=0;
}
void split(int p,int v,int &a,int &b){
	if(!p) return (void)(a=b=0);
	pushdown(p);
	if(tr[p].id<=v) a=p,split(tr[p].r,v,tr[a].r,b);
	else b=p,split(tr[p].l,v,a,tr[p].l);
	pushup(p);
}
int merge(int u,int v){
	if(!u||!v) return u+v;
	pushdown(u),pushdown(v);
	if(tr[u].k<=tr[v].k){
		tr[u].r=merge(tr[u].r,v);
		pushup(u);
		return u;
	}
	else{
		tr[v].l=merge(u,tr[v].l);
		pushup(v);
		return v;
	}
}
void update(int l,int r,int v){
	int a=0,b=0,c=0;
	split(rt,r,b,c),split(b,l-1,a,b);
	up(b,v);
	rt=merge(merge(a,b),c);
}
void insert(int p){
	int a=0,b=0;
	split(rt,p-1,a,b);
	rt=merge(merge(a,new_node(p,0)),b);
}
pr qry(int p){
	if(!p) return mp(0,0);
	pr s=(tr[p].v?mp(tr[p].id,tr[p].v):mp(0,0));
	pushdown(p);
	if(tr[tr[p].r].w) s=max(s,qry(tr[p].r));
	else s=max(s,qry(tr[p].l));
	return s;
}
pr query(int p){
	int a=0,b=0;
	split(rt,p,a,b);
	pr k=qry(a);
	rt=merge(a,b);
	return k;
}
int find(int p){
	return (f[p]==p?p:f[p]=find(f[p])); 
}
void merge(int u,int v,int i){
	u=find(u),v=find(v);
	if(u==v) return;
	if(s[u]<s[v]) swap(u,v);
	f[v]=u,s[u]+=s[v]; 
	st[i].push_back({v,minn[u]});
	minn[u]=min(minn[u],minn[v]);
}
void del(pr k){
	int x=k.fi,y=k.se;
	s[f[x]]-=s[x],minn[f[x]]=y;
	f[x]=x;
	insert(max(minn[x],y));
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) w[i]=f[i]=minn[i]=i,s[i]=1;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		w[x]=min(w[x],y);
		v[y].push_back(x);
	}
	for(int i=1;i<=n;i++){
		int l=w[i];
		for(int j=i;j>l;){
			int v=minn[find(j)]-1;
			merge(l,j,i);
			j=v;
		}
	}
	cin>>lim;
	for(int i=1;i<=lim;i++) cin>>a[i]>>b[i]>>c[i]>>d[i],qr[b[i]].push_back(i),assert(a[i]<b[i]),assert(c[i]<d[i]);
	q.push(1);
	for(int i=1;i<=n;i++) if(minn[find(i)]==i) rt=merge(rt,new_node(i,0));
	for(int i=n;i>1;i--){
		while(q.top()>i) q.pop();
		int l=q.top();
		while(st[i].size()) del(st[i].back()),st[i].pop_back();
		for(int x:v[i]) q.push(x);
		update(l,i,i);
		for(int id:qr[i]){
			pr k=query(a[id]);
			L[id]=k.fi,R[id]=k.se;
		}
	}
	for(int i=1;i<=lim;i++) cout<<(c[i]>=L[i]&&d[i]<=R[i]?"YES\n":"NO\n");
	return 0;
}
```
