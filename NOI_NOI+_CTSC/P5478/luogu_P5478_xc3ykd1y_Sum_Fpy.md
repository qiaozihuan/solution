题意是给你一棵树，每个点有一个武力值的可重集合，每一次有修改集合和查询路径上所有集合中元素的前 $k$ 大值。树上路径查询，直接树剖加线段树。问题是怎么求这个集合。直接暴力给每个节点赋一个 multiset，因为 $k$ 的取值很小。为了防止炸掉，每次合并时强制令合并集合大小不超过 $k$ 即可。

关于怎么卡常。一个就是上面的优化，另一个就是询问函数不要直接返回集合。可以把一个空集合塞进去，对其加入元素就行。速度还行。

::::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define il inline
using namespace std;
#define rep(x,l,r) for(int x=l;x<=r;++x)
#define per(x,r,l) for(int x=r;x>=l;--x)
#define l(p) p<<1
#define r(p) p<<1|1

il ll read(){
	ll k=0,f=1; char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		k=(k<<1)+(k<<3)+(c^48);
		c=getchar();
	}
	return f*k;
}

const int N=5e4+10;
int n,m,k,q;
int val[N],liv[N];

struct node{
	int l,r;
	multiset<int,greater<int>> s; 
}t[N*4];

struct edge{
	int nxt,v;
}E[N*2];
int head[N],cnt;

il void add(int u,int v){
	E[++cnt]={head[u],v};
	head[u]=cnt;
}

int f[N],dep[N],siz[N],top[N],son[N],id[N],tot;

void dfs1(int x,int fa){
	dep[x]=dep[fa]+1;
	siz[x]=1;
	f[x]=fa;
	son[x]=0;
	for(int i=head[x];i;i=E[i].nxt){
		int v=E[i].v;
		if(v==fa) continue;
		dfs1(v,x);
		siz[x]+=siz[v];
		if(siz[son[x]]<siz[v]) son[x]=v;
	}
}

void dfs2(int x,int topf){
	top[x]=topf;
	id[x]=++tot;
	if(!son[x]) return;
	dfs2(son[x],topf);
	for(int i=head[x];i;i=E[i].nxt){
		int v=E[i].v;
		if(v==f[x]||v==son[x]) continue;
		dfs2(v,v);
	}
}
void pushup(int p){
	auto &ls=t[l(p)].s;
	auto &rs=t[r(p)].s;
	t[p].s.clear();
	auto itl=ls.begin(),itr=rs.begin();
	while(t[p].s.size()<k&&itl!=ls.end()&&itr!=rs.end()){
		if(*itl>=*itr) t[p].s.insert(*itl++);
		else t[p].s.insert(*itr++);
	}
	while(t[p].s.size()<k&&itl!=ls.end()) t[p].s.insert(*itl++);
	while(t[p].s.size()<k&&itr!=rs.end()) t[p].s.insert(*itr++);
}

void build(int p,int l,int r){
	t[p].l=l,t[p].r=r;
	t[p].s.clear();
	if(l==r) return;
	int mid=(l+r)>>1;
	build(l(p),l,mid);
	build(r(p),mid+1,r);
}

void update(int p,int pos,int v1,int v2){
	if(t[p].l==t[p].r){
		if(v1){
			auto it=t[p].s.find(v1);
			if(it!=t[p].s.end()) t[p].s.erase(it);
		}
		if(v2) t[p].s.insert(v2);
		return;
	}
	int mid=(t[p].l+t[p].r)>>1;
	if(pos<=mid) update(l(p),pos,v1,v2);
	else update(r(p),pos,v1,v2);
	pushup(p);
}
void ask(int p,int l,int r,multiset<int,greater<int>> &res){
	if(l<=t[p].l && t[p].r<=r){
		for(auto num:t[p].s){
			res.insert(num);
			if((int)res.size()>k) res.erase(--res.end());
		}
		return;
	}
	int mid=(t[p].l+t[p].r)>>1;
	if(l<=mid) ask(l(p),l,r,res);
	if(r>mid) ask(r(p),l,r,res);
}
void query(int x,int y,multiset<int,greater<int>> &res){
	while(top[x]!=top[y]){
		if(dep[top[x]] < dep[top[y]]) swap(x,y);
		ask(1,id[top[x]],id[x],res);
		x=f[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	ask(1,id[x],id[y],res);
}

int main(){
	n=read();
	rep(i,1,n-1){
		int u=read(),v=read();
		add(u,v),add(v,u);
	}
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,tot);
	m=read();
	rep(i,1,m){
		val[i]=read();
		liv[i]=read();
	}
	q=read(),k=read();
	rep(i,1,m) update(1,id[liv[i]],0,val[i]);
	while(q--){
		int op=read(),x=read(),y=read();
		if(op==1){
			multiset<int,greater<int>> res;
			query(x,y,res);
			if(res.empty()) puts("-1");
			else{
				bool fir=1;
				for(auto num:res){
					if(!fir) putchar(' ');
					fir=0;
					printf("%d",num);
				}
				putchar('\n');
			}
		}
		else if(op==2){
			update(1,id[liv[x]],val[x],0);
			liv[x]=y;
			update(1,id[liv[x]],0,val[x]);
		}
		else if(op==3){
			update(1,id[liv[x]],val[x],y);
			val[x]=y;
		}
	}
	return 0;
}
```

::::
