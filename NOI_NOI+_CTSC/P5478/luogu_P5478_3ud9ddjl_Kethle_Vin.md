又一道~~水~~紫。
# 思路
依旧拆操作：

- 给一个骑士 $x$ 搬家到 $y$ 相当于是在点 $p_x$ 的骑士集合上删掉 $x$，再在 $y$ 的骑士集合上加入 $x$，这里我在集合里存的是武力值，所以删除和加入的都是 $f_x$。
- 修改骑士 $x$ 的武力值为 $y$ 相当于把 $p_i$ 的骑士集合里的 $f_x$ 删掉，加入一个武力值为 $y$ 的骑士。
- 查询就是路径查前 $k$ 大。

# 实现
首先树上操作肯定要树剖，为了实现维护点上的骑士集合，有个暴力的想法是可以开一棵线段树且线段树的每个节点上都开一个 `multiset` 并把区间内所有点的骑士都放进去，然后暴力合并。这样做显然会爆掉，发现 $k$ 很小，所以可以让线段树上的每个节点只保留至多 $k$ 个骑士，这样显然是对的，因为如果一个骑士在子树内都排不进前 $k$ 名，那么合并后也不可能会在父节点中排进前 $k$ 名，那么对答案也就没有影响，所以在线段树节点上更新时要及时淘汰掉没有前途的骑士。我们可以再在每个点上开一个不淘汰的 `multiset`，因为都是单点修改，所以可以在不淘汰的 `multiset` 上直接删点或加点，修改则一降到底，对于叶节点，直接让他它变成该点上的前 $k$ 名，然后再回溯的过程中在合并更新父亲，注意合并时只合并对答案有贡献的前 $k$ 名，然后就做完了。
# 代码
::::success[代码]
```cpp
#include<bits/stdc++.h>
#define re ree()
#define LL int
#define pii pair<int,int>
#define pll pair<int,int>
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define debug(x) cout<<'\n'<<#x<<':'<<x<<'\n';
using namespace std;
inline int ree()																										{int x=0,f=1;char c=0;while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c-'0');c=getchar();}return x*f;}
const int maxn=5e4+7;
int inf=1e9+7,f[maxn],p[maxn],n,m,q,k,rt,mod,head[maxn],val[maxn],tot,l[maxn],r[maxn],vis[maxn],dep[maxn],fa[maxn],toot,siz[maxn],son[maxn],top[maxn],id[maxn];
multiset<int,greater<int> > a[maxn],pre[maxn],st[maxn];
struct Segment{
	int l,r;
	multiset<int,greater<int> > kig;
}t[maxn<<2];

inline void clean(multiset<int,greater<int> > &a){
	while(!a.empty()&&a.size()>k){
		a.erase(--a.end());
	}
	return ;
}

inline void merge1(multiset<int,greater<int> > &a,multiset<int,greater<int> > &b){
	if(b.empty()){
		return ;
	}
	int cnt=1;
	for(auto i=b.begin();i!=b.end();i++){
		if(cnt>k){
			return;
		}
		a.insert(*i);
		cnt++;
	}
	return ;
}

inline void pull(multiset<int,greater<int> > &a,multiset<int,greater<int> > b){
	int cnt=1;
	if(b.empty()){
		return ;
	}
	for(auto i=b.begin();i!=b.end();i++){
		if(cnt>k){
			return;
		}
		a.insert(*i);
		cnt++;
	}
	return ;
}

inline void build(int p,int x,int y){
	t[p].l=x;
	t[p].r=y;
	if(x==y){
		merge1(t[p].kig,a[x]);
		return ;
	}
	int mid=(x+y)>>1;
	build(ls(p),x,mid);
	build(rs(p),mid+1,y);
	merge1(t[p].kig,t[ls(p)].kig);
	merge1(t[p].kig,t[rs(p)].kig);
	multiset<int,greater<int> > tmp;
	merge1(tmp,t[p].kig);
	t[p].kig.clear();
	t[p].kig=tmp;
	clean(t[p].kig);
	return ;
}

inline void goes(int p,int pos,int v){   //str=v at pos goes
	if(t[p].l==t[p].r){
		t[p].kig.clear();
		merge1(t[p].kig,a[pos]);
		return ;
	}
	int mid=(t[p].l+t[p].r)>>1;
	if(pos<=mid){
		goes(ls(p),pos,v);
	}
	else{
		goes(rs(p),pos,v);
	}
	t[p].kig.clear();
	merge1(t[p].kig,t[ls(p)].kig);
	clean(t[p].kig);
	merge1(t[p].kig,t[rs(p)].kig);
	clean(t[p].kig);
	return ;
}

inline void comes(int p,int pos,int v){   //str=v at pos comes
	if(t[p].l==t[p].r){
		t[p].kig.clear();
		merge1(t[p].kig,a[pos]);
		return ;
	}
	int mid=(t[p].l+t[p].r)>>1;
	if(pos<=mid){
		comes(ls(p),pos,v);
	}
	else{
		comes(rs(p),pos,v);
	}
	t[p].kig.clear();
	merge1(t[p].kig,t[ls(p)].kig);
	clean(t[p].kig);
	merge1(t[p].kig,t[rs(p)].kig);
	clean(t[p].kig);
	return ;
}

inline void changed(int p,int pos,int bef,int now){   //str=bef at pos became now
	goes(1,pos,bef);
	comes(1,pos,now);
	return ;
}

inline multiset<int,greater<int> > ask(int p,int x,int y){
	if(x<=t[p].l&&y>=t[p].r){
		clean(t[p].kig);
		return t[p].kig;
	}
	multiset<int,greater<int> > res;
	int mid=(t[p].l+t[p].r)>>1;
	if(x<=mid){
		pull(res,ask(ls(p),x,y));
	}
	if(y>mid){
		pull(res,ask(rs(p),x,y));
	}
	clean(res);
	return res;
}

struct node{
	int nxt,to;
}e[maxn<<1];

inline void add(int x,int y){
    e[++tot].to=y;
    e[tot].nxt=head[x];
    head[x]=tot;
    return ;
}

inline void dfs1(int x,int f,int deep){
	fa[x]=f;
	siz[x]=1;
	dep[x]=deep;
	int tmp=-1;
	for(int i=head[x];i;i=e[i].nxt){
		int y=e[i].to;
		if(y==fa[x]){
			continue;
		}
		dfs1(y,x,dep[x]+1);
		siz[x]+=siz[y];
		if(siz[y]>tmp){
			tmp=siz[y];
			son[x]=y;
		}
	}
	return ;
}

inline void dfs2(int x,int tp){
	id[x]=++toot;
	r[x]=toot;
	top[x]=tp;
	l[x]=id[x];
	//merge1(a[toot],pre[x]);
	a[toot]=pre[x];
	if(son[x]==0){
		return ;
	}
	dfs2(son[x],tp);
	for(int i=head[x];i;i=e[i].nxt){
		int y=e[i].to;
		if(y==fa[x]||y==son[x]){
			continue;
		}
		dfs2(y,y);
	}
	r[x]=toot;
	return ;
}

inline void qpath(int x,int y){
	multiset<int,greater<int> > res;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]){
			swap(x,y);
		}
		pull(res,ask(1,id[top[x]],id[x]));
		x=fa[top[x]];
		clean(res);
	}
	if(id[x]>id[y]){
		swap(x,y);
	}
	pull(res,ask(1,id[x],id[y]));
	clean(res);
	if(res.empty()){
		puts("-1");
	}
	else{
		int cnt=1;
		int tmpp=res.size();
		for(auto i=res.begin();i!=res.end();i++){
			if(cnt>min(tmpp,k)){
				break;
			}
			cnt++;
			cout<<*i<<' ';
		}
		puts("");
	}
	return ;
}

inline int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]){
			swap(x,y);
		}
		x=fa[top[x]];
	}
	if(id[x]>id[y]){
		swap(x,y);
	}
	return x;
}

inline void apath(int x,int y,int del){
	/*while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]){
			swap(x,y);
		}
		changed(1,id[top[x]],id[x],del);
		x=fa[top[x]];
	}
	if(id[x]>id[y]){
		swap(x,y);
	}
	changed(1,id[x],id[y],del);*/
	return ;
}

int main(){
	n=re;
	rt=1;
	for(int i=2;i<=n;i++){
		int x,y;
		x=re;
		y=re;
		add(x,y);
		add(y,x);
	}
	m=re;
	for(int i=1;i<=m;i++){
		f[i]=re;
		p[i]=re;
		pre[p[i]].insert(f[i]);
	}q=re;
	k=re;
	dfs1(rt,0,1);
	dfs2(rt,rt);
	build(1,1,n);
	while(q--){
		int opt,x,y;
		opt=re;
		if(opt==1){
			x=re;
			y=re;
			qpath(x,y);
		}
		if(opt==2){       //change pos
			x=re;
			y=re;
			int fr=id[p[x]],de=id[y],val=f[x];
			auto it=a[fr].find(val);
			a[fr].erase(it);
			goes(1,fr,val);
			a[de].insert(val);
			comes(1,de,val);
			p[x]=y;
		}
		if(opt==3){       //change value
			x=re;
			y=re;
			int val=f[x],fr=id[p[x]];
			auto it=a[fr].find(val);
			a[fr].erase(it);
			goes(1,id[p[x]],val);
			a[fr].insert(y);
			comes(1,id[p[x]],y);
			f[x]=y;
		}
	}
	return 0;
}
```

::::
## 闲话
- 如果用函数合并的话，要传实参，不然代码就会合并棍木。
- 人生第二道不看题解过掉的紫纪念一下。
- 玩 `multiset` 等 STL 时，一定要注意防止越界。
- 我的代码实现太乐色了，仅供参考。
