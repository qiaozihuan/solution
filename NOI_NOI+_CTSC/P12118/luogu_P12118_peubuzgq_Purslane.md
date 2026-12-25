# Solution

假设你知道了所有连通块的大小 $s_i$，怎么计算答案。

容易发现，将 $s$ 从大到小排序，那么 $\sum_{i} (-1)^{i-1} s_i$ 就是答案。

唉所以你只需要动态维护 $s$。而显然任意一次修改只会对 $O(1)$ 个 $s$ 产生影响，所以我们只需要把修改做出来就行了。

这是动态图连通性问题，很难（注意不是不可以）在线的去做。

但是删的边是有特点的！考虑维护每个时刻的最小生成树。

如果一个点不在最小生成树上，说明存在一个一组边，他们的连通性可以替代这条边，但是权值都更小。因此这条边永远不会对连通性产生影响，直接删掉就好了。

而动态维护最小生成树是可做的，直接上 LCT 即可。

复杂度均摊单 log。只要会写 LCT 就不难！

但是我不会写 LCT，调到了夜里一点。 /fn

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e6+10;
int n,q;
namespace LCT {
	struct Node {
		int s[2],val,fa,flp,sze,lsze;
		pair<int,int> mx;	
	}t[MAXN];
	void sswap(int u) {return t[u].flp^=1,swap(t[u].s[0],t[u].s[1]),void();}
	void push_down(int u) {if(t[u].flp) sswap(t[u].s[0]),sswap(t[u].s[1]);return t[u].flp=0,void();}
	void push_up(int u) {
		t[u].mx={t[u].val,u},t[u].sze=(u<=n)+t[u].lsze;
		if(t[u].s[0]) t[u].mx=max(t[u].mx,t[t[u].s[0]].mx),t[u].sze+=t[t[u].s[0]].sze;
		if(t[u].s[1]) t[u].mx=max(t[u].mx,t[t[u].s[1]].mx),t[u].sze+=t[t[u].s[1]].sze;
		return ;
	}
	int is_root(int u) {return u!=t[t[u].fa].s[0]&&u!=t[t[u].fa].s[1];}
	int get(int u) {return u==t[t[u].fa].s[1];}
	void update(int u) {if(!is_root(u)) update(t[u].fa);return push_down(u),void();}
	void rotate(int u) {
		int fa=t[u].fa,s=get(u),op=get(fa);
		if(!is_root(fa)) t[t[fa].fa].s[op]=u;t[u].fa=t[fa].fa;
		t[t[u].s[s^1]].fa=fa,t[fa].fa=u,t[fa].s[s]=t[u].s[s^1],t[u].s[s^1]=fa;
		return push_up(fa),push_up(u),void();
	}
	void splay(int u) {update(u); for(int f=t[u].fa;f=t[u].fa,!is_root(u);rotate(u)) if(!is_root(f)) rotate(get(f)==get(u)?f:u);return ;}
	int access(int u) {int lst=0; while(u) splay(u),t[u].lsze-=t[lst].sze,t[u].lsze+=t[t[u].s[1]].sze,t[u].s[1]=lst,push_up(u),lst=u,u=t[u].fa;return lst;}
	int get_root(int u) {int rt=access(u);while(t[rt].s[0]) push_down(rt),rt=t[rt].s[0];return splay(rt),rt;}
	void make_root(int u) {return sswap(access(u)),void();}
	void link(int u,int v) {return make_root(v),splay(v),access(u),splay(u),assert(t[v].s[0]==0),t[v].fa=u,t[u].lsze+=t[v].sze,push_up(u),void();}
	int split(int u,int v) {return make_root(u),access(v);}
	void cut(int u,int v) {return make_root(u),access(v),splay(u),t[u].sze-=t[v].sze,t[u].s[1]=t[v].fa=0,push_up(u),void();}
	pair<int,int> find_mx(int u,int v) {return make_root(u),t[access(v)].mx;}
}
int len[MAXN],u[MAXN],v[MAXN],vis[MAXN];
mt19937 myrand(time(NULL));
priority_queue<pair<int,int>> qq;
namespace FHQ {
	struct Node {int sze,ls,rs,key,val,ans;}t[MAXN];
	void push_up(int u) {
		t[u].sze=t[t[u].ls].sze+t[t[u].rs].sze+1;
		t[u].ans=t[t[u].rs].ans+(t[u].val-t[t[u].ls].ans)*(1-2*(t[t[u].rs].sze&1));
		return ;
	}
	void split(int u,int v,int &p,int &q) {
		if(!u) return p=q=0,void();
		if(t[u].val>=v) return q=u,split(t[u].ls,v,p,t[u].ls),push_up(u),void();
		return p=u,split(t[u].rs,v,t[u].rs,q),push_up(u),void();
	}
	int merge(int u,int v) {
		if(!u||!v) return u|v;
		if(t[u].key<=t[v].key) return t[u].rs=merge(t[u].rs,v),push_up(u),u;
		return t[v].ls=merge(u,t[v].ls),push_up(v),v;	
	}
	queue<int> bin;
	int tot,rt;
	int get_node(int v) {int ans=0;if(!bin.empty()) ans=bin.front(),bin.pop();else ans=++tot;return t[ans]={1,0,0,myrand(),v,v},ans;}
	void del(int v) {int A,B,C;split(rt,v,A,B),split(B,v+1,B,C);return bin.push(B),rt=merge(merge(A,t[B].ls),merge(t[B].rs,C)),void();}
	void ins(int v) {int A,B;split(rt,v,A,B);return rt=merge(merge(A,get_node(v)),B),void();}
	int gans(void) {return t[rt].ans;}
};
int main() {
	scanf("%d %d",&n,&q);
	ffor(i,1,n) LCT::t[i].val=-1,LCT::t[i].sze=1,LCT::t[i].mx={-1,i};
	ffor(i,1,n) FHQ::ins(1);
	int tot=n;
	ffor(i,1,q) {
		char op;
		cin>>op;
		if(op=='a') {
			++tot;
			scanf("%d %d %d",&u[tot],&v[tot],&len[tot]);
			LCT::t[tot].val=len[tot],LCT::t[tot].mx={len[tot],tot};
			int id1=LCT::get_root(u[tot]),id2=LCT::get_root(v[tot]);
			if(id1!=id2) vis[tot]=1,FHQ::del(LCT::t[id1].sze),FHQ::del(LCT::t[id2].sze),FHQ::ins(LCT::t[id1].sze+LCT::t[id2].sze),LCT::link(u[tot],tot),LCT::link(v[tot],tot);
			else {
				auto pr=LCT::find_mx(u[tot],v[tot]);
				if(pr.first>len[tot]) {
					int del=pr.second;
					vis[del]=0,vis[tot]=1;
					LCT::cut(del,u[del]),LCT::cut(del,v[del]);
					LCT::link(u[tot],tot),LCT::link(v[tot],tot);
				}
			}
			qq.push({len[tot],tot});
		}
		else if(op=='r') {
			auto pr=qq.top(); qq.pop();
			if(vis[pr.second]) {
				int del=pr.second,id=LCT::get_root(del);
				FHQ::del(LCT::t[id].sze);
				LCT::cut(del,u[del]),LCT::cut(del,v[del]);
				int id1=LCT::get_root(u[del]),id2=LCT::get_root(v[del]);
				FHQ::ins(LCT::t[id1].sze),FHQ::ins(LCT::t[id2].sze);
			}
		}
		else {
			printf("%d\n",FHQ::gans());
			fflush(stdout);	
		}
	}
	return 0;
}
```

怎么跑的这么慢啊，难过了。
