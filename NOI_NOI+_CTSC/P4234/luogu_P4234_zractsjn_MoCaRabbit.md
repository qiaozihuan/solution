考虑对每个边权限制的最大值求出对应的最小边权，可以试着从小往大扫并插入。

首先，我们这样选边权最大的一定不劣，所以遇到一个大的边，一个小的边和其他边形成了环，直接删掉最小的边。

那么思路就很简单了，用 LCT 维护边的插入与删除，用 `multiset` 维护 LCT 全局边的最小值，然后插入一个边如果不形成环就直接插入，否则删边后插入，然后如果所有点连通，统计答案。

注意不判自环只有 7 分。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    node *s[2],*fa;
    int tag;
    pair<int,int> val,siz;
};
struct LCT{
	node *null;
	node *pt[300010];
	inline LCT(){
	    null=new node;
	    null->val=null->siz={2e9,2e9},null->tag=0;
	    null->s[0]=null->s[1]=null->fa=null;
	}
	inline node *new_node(int x,int id){
		node *p=new node;
		p->val={x,id},p->siz={2e9,2e9},p->tag=0;
		p->s[0]=p->s[1]=p->fa=null;
		return p;
    }
	inline bool qson(node *p){return p->fa->s[1]==p;}
	inline bool isroot(node *p){return (p->fa->s[0]!=p && p->fa->s[1]!=p);}
	inline void pushup(node *p){p->siz=min(p->val,min(p->s[0]->siz,p->s[1]->siz));}
	inline void pushdown(node *p){
		if(!p->tag) return;
		if(p->s[0]!=null) p->s[0]->tag^=1,swap(p->s[0]->s[0],p->s[0]->s[1]);
		if(p->s[1]!=null) p->s[1]->tag^=1,swap(p->s[1]->s[0],p->s[1]->s[1]);
		p->tag=0;
	}
	inline void update(node *p){if(!isroot(p)) update(p->fa);pushdown(p);}
	void rorate(node *p){
    	node *fa=p->fa;
    	node *gf=fa->fa;
    	int k=qson(p);
    	if(!isroot(fa)) gf->s[qson(fa)]=p;
    	p->fa=gf;
    	fa->s[k]=p->s[k^1],p->s[k^1]->fa=fa;
    	p->s[k^1]=fa,fa->fa=p;
    	pushup(fa),pushup(p);
	}
	void splay(node *p){
		update(p);
	    while(!isroot(p)){
	        node *fa=p->fa;
	        node *gf=fa->fa;
	        if(!isroot(fa)){
	            if(qson(p)==qson(fa)) rorate(fa);
	            else rorate(p);
	        }
	        rorate(p);
	    }
	}
	void access(node *p){//将p到根节点都变为实链 
		node *q=null;
		while(p!=null){
			splay(p);
			p->s[1]=q;
			pushup(p);
			q=p,p=p->fa;
		}
	}
	void beroot(node *p){//将p变为根节点 
		access(p),splay(p);
		p->tag^=1,swap(p->s[0],p->s[1]);
	}
	node *find(node *p){//寻找树根 
		access(p),splay(p);
		while(p->s[0]!=null) pushdown(p),p=p->s[0];
		splay(p);
		return p;
	}
	void belink(node *p,node *q){//使有边的p,q在辅助树上有边
		beroot(p);
		access(q);
		splay(q);
	}
	inline bool islink(int a,int b){
		beroot(pt[a]);
		return (find(pt[b])==pt[a]);
	}
	void link(int a,int b){
		beroot(pt[a]);
		if(find(pt[b])!=pt[a]) pt[a]->fa=pt[b];
//		if(find(pt[a])!=find(pt[b]))
//			beroot(pt[a]),pt[a]->fa=pt[b];
	}
	void cut(int a,int b){
		belink(pt[a],pt[b]);
		if(pt[b]->s[0]==pt[a] && pt[a]->s[1]==null)
			pt[b]->s[0]=pt[a]->fa=null;
	}
	pair<int,int> ask(int a,int b){
		belink(pt[a],pt[b]);
		return pt[b]->siz;
	}
	void update(int a,pair<int,int> b){
		splay(pt[a]);
		pt[a]->val=b;
		pushup(pt[a]);
	}
}s;
int n,m;
struct edge{
	int u,v,w;
}e[200010];
inline bool operator < (edge x,edge y){
	return x.w<y.w;
}
multiset<pair<int,int> >ss;
int main() {
    ios::sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) s.pt[i]=s.new_node(2e9,i);
	for(int i=1;i<=m;i++) cin>>e[i].u>>e[i].v>>e[i].w;
	sort(e+1,e+m+1);
	for(int i=1;i<=m;i++) s.pt[i+n]=s.new_node(e[i].w,i+n);
	int ans=2e9,cnt=n;
	for(int i=1;i<=m;i++){
		if(e[i].u==e[i].v) continue;
		if(s.islink(e[i].u,e[i].v)){
			pair<int,int>t=s.ask(e[i].u,e[i].v);
			s.cut(e[t.second-n].u,t.second),s.cut(e[t.second-n].v,t.second);
			ss.erase({e[t.second-n].w,t.second-n});
			s.link(e[i].u,i+n),s.link(e[i].v,i+n),ss.insert({e[i].w,i});
		}
		else s.link(e[i].u,i+n),s.link(e[i].v,i+n),cnt--,ss.insert({e[i].w,i});
		if(cnt==1) ans=min(ans,e[i].w-ss.begin()->first);
	}
	cout<<ans; 
	return 0;
}
```
