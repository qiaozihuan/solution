感谢洛谷管理员的积极审核。  
#### [原题链接](https://www.luogu.com.cn/problem/P12693)  
我们看到这道题叫动态树，但其实这是一道很板子的重链剖分，不会的[看这里](https://www.luogu.com.cn/problem/P3384)。  
### 具体分析
对于事件 0，我们考虑使用线段树加重链剖分来解决。   
对于事件 1，我们考虑将每条树枝都拆成重链上的区间，操作如下：
```
#define V vector
using P=array<int,2>;//这是一个很好用的结构
V<P> get_path(int u,int v){//摘取区间
    V<P> res;
    while(top[u]!=top[v]){//类比LCA
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        res.push_back({id[top[u]],id[u]});
        u=fa[top[u]];
    }
    if(dep[u]>dep[v]) swap(u,v);
    res.push_back({id[u],id[v]});
    return res;
}
```
可以看到，这个操作很像树剖求最近公共祖先，因为树上两个节点之间的路径经过它们的最近公共祖先。   
但是我们把树枝拆开了，还需要将这些区间合并起来，做到不重不漏。因此我们采用根据左端点排序的方式来排序区间，最后用一个指针来合并。具体操作如下：
```
            int k;cin>>k;
            V<P> t;
            for(int i=0;i<k;i++){
                int u,v;cin>>u>>v;
                auto path = get_path(u,v);
                for(auto i:path){
                	int l=i[0],r=i[1];
                    if(l>r) swap(l,r);
                    t.push_back({l,r});
                }
            }
            // 合并区间
            sort(t.begin(),t.end());//这里不使用自定义的函数是因为array<int,2>按照关键字排序，其中L为第一关键字，R为第二关键字
            int ans=0;
            if(!t.empty()){
                int l=t[0][0],r=t[0][1];
                for(int i=1;i<t.size();i++){
                    if(t[i][0]<=r){
                        r=max(r,t[i][1]);
                    }else{
                        ans=(ans+lls.query(1,l,r))%mod;
                        l=t[i][0];
                        r=t[i][1];
                    }
                }
                ans=(ans+lls.query(1,l,r))%mod;
            }
            cout<<ans<<"\n";
```
好了，所有事件都处理完了，那么就把完整代码放上来。
### AC code
```
#include<bits/stdc++.h>
#define int long long
#define bug cout<<"BUG\n"
#define V vector
using namespace std;
const int N=2e5+10;
const int mod=(1ll<<31);
struct SegTree{
	struct node{
		int l,r,w,tag;
	};
	V<node>a;
	SegTree(int _n):a(_n*4+2){}
	inline int ls(int x){return x<<1;}
	inline int rs(int x){return x<<1|1;}
	void push_up(int x){
		a[x].w=a[ls(x)].w+a[rs(x)].w;
		a[x].w%=mod;
	}
	void addtag(int x,int w){
		(a[x].tag+=w)%=mod;
		(a[x].w+=w*(a[x].r-a[x].l+1))%=mod;
	}
	void push_down(int x){
		if(!a[x].tag)return;
		addtag(ls(x),a[x].tag);
		addtag(rs(x),a[x].tag);
		a[x].tag=0;
	}
	void build(int x,int l,int r,V<int>&b){
		a[x].l=l;a[x].r=r;
		if(l==r){
			a[x].w=b[l]%mod;
			return;
		}
		int mid=l+r>>1;
		build(ls(x),l,mid,b);build(rs(x),mid+1,r,b);
		push_up(x);
	}
	void update(int x,int L,int R,int w){
		w%=mod;
		if(a[x].l>=L&&a[x].r<=R){
			addtag(x,w);
			return;
		}
		push_down(x);
		int mid=(a[x].l+a[x].r)>>1;
		if(L<=mid)update(ls(x),L,R,w);
		if(R>mid)update(rs(x),L,R,w);
		push_up(x);
	}
	int query(int x,int L,int R){
		if(a[x].l>R||a[x].r<L) return 0;
		if(a[x].l>=L&&a[x].r<=R) return a[x].w;
		push_down(x);
		int res=0,mid=(a[x].l+a[x].r)>>1;
		if(L<=mid) (res+=query(ls(x),L,R))%=mod;
		if(R>mid) (res+=query(rs(x),L,R))%=mod;
		return (res+mod)%mod;
	}
};
using P=array<int,2>;
V<V<int> >e;
V<int>id,siz,son,val,former,fa,dep,top;
int cnt=0;
void dfs1(int u,int fat){
	fa[u]=fat;
	dep[u]=dep[fat]+1;
	siz[u]=1;
	for(int v:e[u]){
		if(v==fat)continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(!son[u]||siz[son[u]]<siz[v]) son[u]=v;
	}
}
void dfs2(int u,int tp){
	top[u]=tp;
	id[u]=++cnt;
	val[cnt]=former[u];
	if(!son[u])return;
	dfs2(son[u],tp);
	for(int v:e[u]){
		if(v==fa[u]||v==son[u])continue;
		dfs2(v,v);
	}
}
void update(SegTree &lls,int u,int w){//在u的子树加w
	lls.update(1,id[u],id[u]+siz[u]-1,w);
}
V<P> get_path(int u,int v){//摘取区间
    V<P> res;
    while(top[u]!=top[v]){//类比LCA
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        res.push_back({id[top[u]],id[u]});
        u=fa[top[u]];
    }
    if(dep[u]>dep[v]) swap(u,v);
    res.push_back({id[u],id[v]});
    return res;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int n;cin>>n;
	e.resize(n+1);id.resize(n+1);fa.resize(n+1);
	val.resize(n+1);former.resize(n+1);top.resize(n+1);
	siz.resize(n+1);son.resize(n+1);dep.resize(n+1);
	for(int i=1,a,b;i<n;i++){
		cin>>a>>b;
		e[a].push_back(b);e[b].push_back(a);
	}
	dfs1(1,0);dfs2(1,1);//树剖
	SegTree lls(n+1);lls.build(1,1,n,val);//定义线段树并建树
	int q;cin>>q;
	while(q--){
		int op;
		cin>>op;
		if(!op){//修改
			int u,w;
			cin>>u>>w;
			update(lls,u,w);
		}else{
			int k;cin>>k;
            V<P> t;
            for(int i=0;i<k;i++){
                int u,v;cin>>u>>v;
                auto path = get_path(u,v);
                for(auto i:path){
                	int l=i[0],r=i[1];
                    if(l>r) swap(l,r);
                    t.push_back({l,r});
                }
            }
            // 合并区间
            sort(t.begin(),t.end());
            int ans=0;
            if(!t.empty()){
                int l=t[0][0],r=t[0][1];
                for(int i=1;i<t.size();i++){
                    if(t[i][0]<=r){
                        r=max(r,t[i][1]);
                    }else{
                        ans=(ans+lls.query(1,l,r))%mod;
                        l=t[i][0];
                        r=t[i][1];
                    }
                }
                ans=(ans+lls.query(1,l,r))%mod;
            }
            cout<<ans<<"\n";
		}
	}
	return 0;
}
```
