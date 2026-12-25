补充一下目前在题解区中还未出现的点分树做法。（尽管很劣）

首先，题目要求在修改边权后求动态直径，有一个显然的 $O(nq)$ 做法，直接两次 dfs，一次从 $1$ 号点找出离它最远的点 $u$，再从点 $u$ 找出离它最远的点 $v$，$u,v$ 即为直径的两个端点，但显然无法通过。

考虑优化该询问过程：求出离某个点最远的点的可能答案显然是该点上级分治中心中，与该点不属于同一子树的最远点，通过此手段+线段树维护可以在 $O(\log^2 n)$ 的时间内求出最远点。

考虑边的修改：设修改的边的端点分别为 $u,v$，则二者在点分树上为祖孙关系，设 $u$ 是 $v$ 的子孙，则可以从 $u$ 不断向上跳点分树上的祖先，修改答案。

时间复杂度：$O(n\log^2n)$，空间复杂度：$O(n\log^2n)$。

然后你会发现你可能会 MLE，因为空间常数太大，考虑卡卡常数。

容易发现，我们不需要建立值域范围在 $[1,n]$ 的线段树，而是可以在本分治中心 dfs 时新编一个 $dfn$，建立值域范围 $[1,siz]$ 的线段树即可（同时也方便了去除同一子树的影响），空间复杂度优化为 $O(n\log n)$。

贴个代码，大家可以参考一下（应该是本题最劣解了）。

```cpp
#include<bits/stdc++.h>
using namespace std;
map<int,pair<int,int>>mp2;
map<pair<int,int>,long long>mp;
const int N=1e5+5;
const long long inf=1e18;
int n,q,head[N],tot,sz[N],siz[N],son[N],fa[N],rt,cnt,root[N],in[20][N],out[20][N],num,newd[N],minn[N],maxn[N];
long long v[N],type;
bool vis[N]; 
struct edge{
	int nxt,to;
	long long val;
}e[N<<1];
inline void add(int a,int b,long long c){
	e[++tot]={head[a],b,c};head[a]=tot;
}
struct node{
	long long v;
	int id;
	inline bool operator>(node b){
		if(v^b.v)return v>b.v;
		return id<b.id;
	}
};
const node g={-inf,0};
inline node Max(node& a,node b){
	return (a>b)?a:b;
}
struct tree{
	int lc,rc;
	node maxn;
	long long tag;
}t[N*35];
inline void up(int p){
	t[p].maxn=Max(t[t[p].lc].maxn,t[t[p].rc].maxn);
}
inline void add(int p,long long v){
	t[p].maxn.v+=v,t[p].tag+=v;
}
inline void spread(int p){
	if(t[p].tag){
		add(t[p].lc,t[p].tag),add(t[p].rc,t[p].tag);
		t[p].tag=0;
	}
}
inline void change(int& p,int l,int r,int ql,int qr,long long v){
	if(!p)p=++tot,t[p].maxn=g;
	if(ql<=l&&r<=qr){
		add(p,v);
		return ;
	}
	spread(p);
	int mid=l+r>>1;
	if(ql<=mid)change(t[p].lc,l,mid,ql,qr,v);
	if(qr>mid)change(t[p].rc,mid+1,r,ql,qr,v);
	up(p);
}
inline void insert(int&p,int l,int r,int pos,long long v,int id){
	if(!p)p=++tot,t[p].maxn=g;
	if(l==r){
		t[p].maxn.v=v,t[p].maxn.id=id;
		return ;
	}
	int mid=l+r>>1;
	if(pos<=mid)insert(t[p].lc,l,mid,pos,v,id);
	else insert(t[p].rc,mid+1,r,pos,v,id);
	up(p);
}
inline node query(int p,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr)return t[p].maxn;
	spread(p);
	int mid=l+r>>1;
	node ans=g;
	if(ql<=mid)ans=Max(ans,query(t[p].lc,l,mid,ql,qr));
	if(qr>mid)ans=Max(ans,query(t[p].rc,mid+1,r,ql,qr));
	return ans;
}
//简单的线段树 
inline void getroot(int x,int fa,int cnt){
	siz[x]=1,son[x]=0;
	for(int i = head[x],y;i;i=e[i].nxt){
		y=e[i].to;
		if(!vis[y]&&y!=fa)getroot(y,x,cnt),siz[x]+=siz[y],son[x]=max(son[x],siz[y]);
	}
	son[x]=max(son[x],cnt-siz[x]);
	if(son[x]<son[rt])rt=x;
}//正常求分治中心 
inline void solve(int x,int fa,long long dis,int id){
	in[newd[id]][x]=++num,insert(root[id],1,sz[id],num,dis,x);
	minn[id]=min(minn[id],in[newd[id]-1][x]),maxn[id]=max(maxn[id],out[newd[id]-1][x]);//记录到上级节点时本子树内的点的dfn序范围 
	for(int i = head[x],y;i;i=e[i].nxt){
		y=e[i].to;
		if(!vis[y]&&y!=fa)solve(y,x,dis+e[i].val,id);
	}
	out[newd[id]][x]=num;
}//预处理本层 
inline void gettree(int x,int cnt){
	minn[x]=1e9,maxn[x]=0;
	vis[x]=1;num=0;sz[x]=cnt,solve(x,0,0,x);
	for(int i = head[x],y;i;i=e[i].nxt){
		y=e[i].to;
		if(!vis[y]){
			int now=(siz[y]<=siz[x])?siz[y]:cnt-siz[x];
			rt=0;
			getroot(y,x,now);fa[rt]=x;newd[rt]=newd[x]+1;gettree(rt,now);
		}
	}
}//正常的建点分树 
inline void cbian(int x,int y,long long v){
	if(x>y)swap(x,y);
	long long w=mp[{x,y}];mp[{x,y}]=v;
	int u = (newd[x]<newd[y])?x:y;
	while(u){
		if(in[newd[u]][x]>in[newd[u]][y])change(root[u],1,sz[u],in[newd[u]][x],out[newd[u]][x],v-w);
		else change(root[u],1,sz[u],in[newd[u]][y],out[newd[u]][y],v-w);
		u=fa[u];
	}
}//修改边 
inline node ask(int x){
	int u = x,l=0,r=0;
	node now=g,w;
	while(u){
		w=g;
		if(!l)w=query(root[u],1,sz[u],1,sz[u]);
		else{
			if(l>1)w=query(root[u],1,sz[u],1,l-1);
			if(r<sz[u])w=Max(w,query(root[u],1,sz[u],r+1,sz[u]));
		}
		w.v+=query(root[u],1,sz[u],in[newd[u]][x],in[newd[u]][x]).v;
		now=Max(now,w);
		l=minn[u],r=maxn[u];
		u=fa[u];
	}
	return now;
}//询问最远点 
int main(){
	t[0].maxn=g;
	scanf("%d%d%lld",&n,&q,&type);son[0]=N;
	for(int i = 1,x,y;i<n;i++){
		scanf("%d%d%lld",&x,&y,&v[0]),add(x,y,v[0]),add(y,x,v[0]);
		if(x>y)swap(x,y);
		mp[{x,y}]=v[0];
		mp2[i]={x,y};
	}tot=0;
	getroot(1,0,n);
	gettree(rt,n);
	int op,x,y,now=1;
	long long v,ans=0;
	while(q--){
		scanf("%d",&x);
		x=(x+ans)%(n-1)+1;
		y=mp2[x].second,x=mp2[x].first;
		scanf("%lld",&v);
		v=(v+ans)%type;
		cbian(x,y,v);
		node x1=ask(1),x2=ask(x1.id);
		printf("%lld\n",ans=x2.v);
	}
	return 0;
}
```
