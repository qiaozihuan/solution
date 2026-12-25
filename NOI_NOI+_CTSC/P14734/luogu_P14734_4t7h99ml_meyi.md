先树链剖分，对每条重链的每种颜色开一个线段树，维护（链上深度最小的该颜色的点的深度，链上深度最大的该颜色的点的深度，链上该颜色的点的最小间距）这个三元组，那么链内通过线段树合并，链间在树剖跳重链时直接合并即可。

LCA 处需要考虑两边的深度最小的该颜色的点构成的间距，答案是这两个点的深度之和减去两倍的 LCA 的深度，特殊处理一下即可。

由于颜色数也是 $\mathcal O(n)$ 级别的，需要使用动态开点线段树。

时间复杂度 $\mathcal O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#pragma GCC optimize("Ofast,no-stack-protector,unroll-loops")
#define ALL(v) v.begin(),v.end()
#define For(i,_) for(int i=0,i##end=_;i<i##end;++i) // [0,_)
#define FOR(i,_,__) for(int i=_,i##end=__;i<i##end;++i) // [_,__)
#define Rep(i,_) for(int i=(_)-1;i>=0;--i) // [0,_)
#define REP(i,_,__) for(int i=(__)-1,i##end=_;i>=i##end;--i) // [_,__)
typedef long long ll;
typedef unsigned long long ull;
#define V vector
#define pb push_back
#define pf push_front
#define qb pop_back
#define qf pop_front
#define eb emplace_back
typedef pair<int,int> pii;
typedef pair<int,ll> pil;
typedef pair<ll,int> pli;
#define fi first
#define se second
const int dir[4][2]={{-1,0},{0,1},{1,0},{0,-1}},inf=0x3f3f3f3f,mod=1e9+7;
const ll infl=0x3f3f3f3f3f3f3f3fll;
template<class T>inline bool ckmin(T &x,const T &y){return x>y?x=y,1:0;}
template<class T>inline bool ckmax(T &x,const T &y){return x<y?x=y,1:0;}
namespace{int init=[](){return cin.tie(nullptr)->sync_with_stdio(false),0;}();}
struct tree_chain{
	int n;
	V<V<int>>to;
	inline tree_chain(int n=0):n(n),to(n){}
	inline void add_edge(int x,int y){
		assert(0<=x),assert(x<n),assert(0<=y),assert(y<n),assert(x!=y);
		to[x].pb(y),to[y].pb(x);
	}
	inline tree_chain(const V<V<int>>&to_){n=(to=to_).size();init();}
	V<int>dep,fa,rev,seg,siz,son,top;
	inline void init(int rt=0){
		V<int>(n).swap(dep),V<int>(n).swap(fa),V<int>(n).swap(siz),V<int>(n,-1).swap(son);
		function<void(int,int)>dfs1=[&](int p,int f){
			if(~f)dep[p]=dep[f]+1;
			fa[p]=f,siz[p]=1;
			for(int i:to[p])
				if(i!=f){
					dfs1(i,p);
					siz[p]+=siz[i];
					if(!~son[p]||siz[i]>siz[son[p]])son[p]=i;
				}
		};
		int cnt=0;
		V<int>(n).swap(rev),V<int>(n).swap(seg),V<int>(n,-1).swap(top);
		dfs1(rt,-1);
		function<void(int,int)>dfs2=[&](int p,int k){
			seg[p]=cnt,rev[cnt++]=p,top[p]=k;
			if(~son[p]){
				dfs2(son[p],k);
				for(int i:to[p])
					if(!~top[i])
						dfs2(i,i);
			}
		};
		dfs2(rt,rt);
	}
};
struct SGT{
    int l,mn,r;
    SGT *ls,*rs;
    inline SGT():l(inf),mn(inf),r(-inf),ls(nullptr),rs(nullptr){}
};
inline void push_up(SGT *&p){
    if(!p->ls)p->l=p->rs->l,p->mn=p->rs->mn,p->r=p->rs->r;
    else if(!p->rs)p->l=p->ls->l,p->mn=p->ls->mn,p->r=p->ls->r;
    else{
        p->l=p->ls->l,p->r=p->rs->r;
        p->mn=min({p->ls->mn,p->rs->l-p->ls->r,p->rs->mn});
    }
}
void insert(SGT *&p,int l,int r,int k){
    if(!p)p=new SGT();
    if(l==r){
        p->l=p->r=k;
        return;
    }
    int mid=l+r>>1;
    if(k<=mid)insert(p->ls,l,mid,k);
    else insert(p->rs,mid+1,r,k);
    push_up(p);
}
void erase(SGT *&p,int l,int r,int k){
    assert(p);
    if(l==r){
        p=nullptr;
        return;
    }
    int mid=l+r>>1;
    if(k<=mid)erase(p->ls,l,mid,k);
    else erase(p->rs,mid+1,r,k);
    if(p->ls||p->rs)push_up(p);
    else p=nullptr;
}
array<int,3> query(SGT *p,int l,int r,int ql,int qr){
    assert(p);
    if(ql<=l&&r<=qr)return {p->l,p->mn,p->r};
    int mid=l+r>>1;
    array<int,3>x{inf,inf,-inf},y{inf,inf,-inf};
    if(p->ls&&ql<=mid)x=query(p->ls,l,mid,ql,qr);
    if(p->rs&&qr>mid)y=query(p->rs,mid+1,r,ql,qr);
    if(x[0]==inf&&x[2]==-inf)return y;
    if(y[0]==inf&&y[2]==-inf)return x;
    return {x[0],min({x[1],y[0]-x[2],y[1]}),y[2]};
}
int main(){
    int t_case=1;
    //scanf("%d",&t_case);
    while(t_case--){
        int n,q;
        scanf("%d%d",&n,&q);
        V<int>a(n);
        for(int &i:a)scanf("%d",&i);
        V<V<int>>to(n);
        For(_,n-1){
            int x,y;
            scanf("%d%d",&x,&y),--x,--y;
            to[x].pb(y),to[y].pb(x);
        }
        V<map<int,SGT*>>p(n);
        tree_chain tc(to);
        V<int>ped(n);
        For(i,n)ckmax(ped[tc.top[i]],tc.dep[i]);
        For(i,n)insert(p[tc.top[i]][a[i]],tc.dep[tc.top[i]],ped[tc.top[i]],tc.dep[i]);
        while(q--){
            char op;
            while(!isupper(op=getchar()));
            if(op=='U'){
                int x,y;
                scanf("%d%d",&x,&y),--x;
                erase(p[tc.top[x]][a[x]],tc.dep[tc.top[x]],ped[tc.top[x]],tc.dep[x]);
                insert(p[tc.top[x]][a[x]=y],tc.dep[tc.top[x]],ped[tc.top[x]],tc.dep[x]);
            }
            else{
                int x,y,z;
                scanf("%d%d%d",&x,&y,&z),--x,--y;
                int ans=inf,u=inf,v=inf;
                while(tc.top[x]!=tc.top[y]){
                    if(tc.dep[tc.top[x]]<tc.dep[tc.top[y]])swap(u,v),swap(x,y);
                    auto it=p[tc.top[x]].find(z);
                    if(it!=p[tc.top[x]].end()&&it->se){
                        if(tc.dep[x]==ped[tc.top[x]]){
                            assert(it->se->l!=inf&&it->se->r!=-inf);
                            if(u<inf)ckmin(ans,u-it->se->r);
                            ckmin(ans,it->se->mn);
                            u=it->se->l;
                        }
                        else{
                            array<int,3>ret=query(it->se,tc.dep[tc.top[x]],ped[tc.top[x]],tc.dep[tc.top[x]],tc.dep[x]);
                            if(ret[0]<inf&&ret[2]>-inf){
                                if(u<inf)ckmin(ans,u-ret[2]);
                                ckmin(ans,ret[1]);
                                u=ret[0];
                            }
                        }
                    }
                    x=tc.fa[tc.top[x]];
                }
                if(tc.dep[x]>tc.dep[y])swap(u,v),swap(x,y);
                auto it=p[tc.top[x]].find(z);
                if(it!=p[tc.top[x]].end()&&it->se){
                    array<int,3>ret=query(it->se,tc.dep[tc.top[x]],ped[tc.top[x]],tc.dep[x],tc.dep[y]);
                    if(ret[0]<inf&&ret[2]>-inf){
                        if(v<inf)ckmin(ans,v-ret[2]);
                        ckmin(ans,ret[1]);
                        v=ret[0];
                    }
                }
                if(u<inf&&v<inf)ckmin(ans,u+v-(tc.dep[x]<<1));
                printf("%d\n",ans<inf?ans:-1);
            }
        }
    }
    return 0;
}
```
