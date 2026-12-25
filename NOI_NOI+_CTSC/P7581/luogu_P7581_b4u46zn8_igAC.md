# $\text{Description}$

学到了 $O(n)$ 空间线段树合并，遂记之。

[link](https://www.luogu.com.cn/problem/P7581)

简要题意：

给定一棵以 $1$ 为根的带权树，记 $dep_u$ 表示 $u$ 节点的深度，有 $m$ 次询问，每次询问给定 $u,k$，问在 $u$ 的子树中深度为 $dep_u+k$ 的节点的两两距离和。

# $\text{Solution}$

一种奇怪的线段树合并做法。

我们给每个节点都开一棵线段树，设当前节点为 $u$，对于位置 $i$ 记录以下信息：

- $cnt_i$ 表示有多少深度为 $i$ 的节点。

- $sum_i$ 表示深度为 $i$ 的点的 $\sum_v dis(u,v)$。

- $ans_i$ 表示答案。

设 $u,v$ 为 $x$ 的两棵子树，对于每一种深度 $i$，$x$ 节点的 $cnt_i$ 和 $sum_i$ 合并后变化是显然的，而 $ans_i$ 的变化为：

$$
\begin{aligned}

ans_{x,i}&=ans_{u,i}+ans_{v,i}+\sum_{u'\in \text{subtree} _ u|dep_{u'}=i}\sum_{v'\in \text{subtree} _ v|dep_{v'}=i} dis(u',v')\\
&=ans_{u,i}+ans_{v,i}+\sum_{u'\in \text{subtree} _ u|dep_{u'}=i}\sum_{v'\in \text{subtree} _ v|dep_{v'}=i}(dis(u',x)+dis(v',x))\\
&=ans_{u,i}+ans_{v,i}+sum_{u,i} \times cnt_{v,i} + sum_{v,i} \times cnt_{u,i}

\end{aligned}
$$

合并的过程可以用线段树合并维护，$sum_i$ 需要动态维护，而我们知道 $u \to fa_u$ 这一步所有 $u$ 子树中的点的 $dis$ 都增加了 $dis_{u,fa_u}$ 区间加维护即可。

综上我们的做法已经明确了，但是空间复杂度似乎不允许我们这么做，这时候可以用到 [$O(n)$ 空间复杂度线段树合并 orz](https://www.luogu.com/article/cgu2m3b5)，这样这个做法就没有问题了。

时间复杂度 $O(n \log n)$，**空间复杂度 $O(n)$**。

# $\text{Code}$

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ls(p) node[p].ls
#define rs(p) node[p].rs
#define N 1000005
#define Mod 1000000007
using namespace std;
int read(){
	int x=0,f=1,ch=getchar();
	for(;!isdigit(ch);ch=getchar()) f=(ch=='-')?-1:1;
	for(;isdigit(ch);ch=getchar()) x=(x<<3)+(x<<1)+(ch^48);
	return x*f;
}
int add(int x,int y){return x+y>=Mod?x+y-Mod:x+y;}
void Add(int &x,int y){x=add(x,y);}
int n,m,head[N],tot,rt[N],idx,deep[N],ans[N],stk[N<<1],top;
int Size[N],son[N],pre[N];
struct Edge{int to,nxt,val;}e[N<<1];
struct Query{int k,id;};
vector<Query>vec[N];
void add_edge(int x,int y,int z){
	e[++tot].to=y;
	e[tot].val=z;
	e[tot].nxt=head[x];
	head[x]=tot;
}
struct Segment{
	int ls,rs;
	int sum,cnt,ans;
	int tag;
}node[N<<1];//实测开两倍够用，考试的时候怕 RE 可以多开一些
int New(){return top?stk[top--]:++idx;}
void spread(int p){
	if(node[p].tag){
		if(ls(p)){
			Add(node[ls(p)].sum,((ll)node[ls(p)].cnt*node[p].tag)%Mod);
			Add(node[ls(p)].tag,node[p].tag);
		}
		if(rs(p)){
			Add(node[rs(p)].sum,((ll)node[rs(p)].cnt*node[p].tag)%Mod);
			Add(node[rs(p)].tag,node[p].tag);
		}
		node[p].tag=0;
	}
}
void modily(int &p,int l,int r,int x,int d){
	if(!p) p=New();
	Add(node[p].sum,d),Add(node[p].cnt,1);
	if(l==r) return;
	spread(p);
	int mid=(l+r)>>1;
	if(x<=mid) modily(ls(p),l,mid,x,d);
	else modily(rs(p),mid+1,r,x,d);
}
void change(int p,int l,int r,int ql,int qr,int d){
	if(!p) return;
	if(ql<=l && r<=qr){
		Add(node[p].sum,((ll)node[p].cnt*d)%Mod);
		Add(node[p].tag,d);
		return;
	}
	spread(p);
	int mid=(l+r)>>1;
	if(ql<=mid) change(ls(p),l,mid,ql,qr,d);
	if(qr>mid) change(rs(p),mid+1,r,ql,qr,d);
}
int query(int p,int l,int r,int x){
	if(!p) return 0;
	if(l==r) return node[p].ans;
	spread(p);
	int mid=(l+r)>>1;
	if(x<=mid) return query(ls(p),l,mid,x);
	else return query(rs(p),mid+1,r,x);
}
int merge(int x,int y,int l,int r){
	if(!x || !y) return x+y;
	if(l==r){
		Add(node[x].ans,node[y].ans);
		Add(node[x].ans,((ll)node[x].sum*node[y].cnt)%Mod);
		Add(node[x].ans,((ll)node[y].sum*node[x].cnt)%Mod);
		Add(node[x].sum,node[y].sum);
		Add(node[x].cnt,node[y].cnt);
		node[y]=(Segment){0,0,0,0,0,0},stk[++top]=y;
		return x;
	}
	int mid=(l+r)>>1;
	spread(x),spread(y);
	ls(x)=merge(ls(x),ls(y),l,mid);
	rs(x)=merge(rs(x),rs(y),mid+1,r);
	node[y]=(Segment){0,0,0,0,0,0},stk[++top]=y;
	return x;
}
void dfs1(int x,int f){
	deep[x]=deep[f]+1,Size[x]=1;
	for(int i=head[x];i;i=e[i].nxt){
		int y=e[i].to;
		if(y==f) continue;
		dfs1(y,x),pre[y]=e[i].val;
		Size[x]+=Size[y];
		if(!son[x] || Size[y]>Size[son[x]]) son[x]=y;
	}
}
void dfs2(int x,int f){
	if(son[x]){
		dfs2(son[x],x);
		change(rt[son[x]],1,n,1,n,pre[son[x]]);
		rt[x]=merge(rt[x],rt[son[x]],1,n);
		for(int i=head[x];i;i=e[i].nxt){
			int y=e[i].to;
			if(y==f || y==son[x]) continue;
			dfs2(y,x);
			change(rt[y],1,n,1,n,pre[y]);
			rt[x]=merge(rt[x],rt[y],1,n);
		}
	}
	modily(rt[x],1,n,deep[x],0);
	for(auto [k,id]:vec[x]) if(deep[x]+k<=n) ans[id]=query(rt[x],1,n,deep[x]+k);
}
int main(){
	n=read(),m=read();
	for(int i=1;i<n;++i){
		int x=read(),y=read(),z=read();
		add_edge(x,y,z);
		add_edge(y,x,z);
	}
	for(int i=1;i<=m;++i){
		int x=read(),k=read();
		vec[x].push_back((Query){k,i});
	}
	dfs1(1,0),dfs2(1,0);
	for(int i=1;i<=m;++i) printf("%d\n",ans[i]);
	return 0;
}
```
