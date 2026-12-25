我比较脑瘫，没有想到用栈刻画匹配，所以有了这个暴力做法。

对于每种颜色的匹配，希望失配的 $0$ 尽量靠左，$1$ 尽量靠右。加入一个 $0$ 如果有 $1$ 能匹配，就匹配最左边的，对于 $1$ 同理；否则考虑调整之前的匹配使形式更优，对于 $0$ 考虑右边的 $1$ 匹配的 $0$ 的最小位置，如果小于当前这个 $0$，就交换一下匹配，然后对于这个靠左的 $0$ 做下去。

这样就过了，感性理解一下调整次数似乎是均摊线性的？那么时间复杂度就是 $O(n\log n)$。

```
#include<bits/stdc++.h>
#include<ext/pb_ds/priority_queue.hpp>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
#define MP make_pair
#define pii pair<int,int>
const double PI=acos(-1.0);
template <class Miaowu>
inline void in(Miaowu &x){
    char c;x=0;bool f=0;
    for(c=getchar();c<'0'||c>'9';c=getchar())f|=c=='-';
    for(;c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c^48);
    x=f?-x:x;
}
const int N=2e5+5;
const int M=5e6+5;
int n,m,a[N],b[N],tot1;
set<int>S2[2][N];
struct SM{
    pii mn[M],mx[M];
    int ind,rt[N],ls[M],rs[M];
    inline pii Mn(pii x,pii y){
        if(x.first==0)return y;
        if(y.first==0)return x;
        return x.first<y.first?x:y;
    }
    inline pii Mx(pii x,pii y){
        if(x.second==0)return y;
        if(y.second==0)return x;
        return x.second>y.second?x:y;
    }
    inline void upd(int &u,int l,int r,int p,int x){
        if(!u)u=++ind;
        if(l==r)return mn[u]=MP(x,p),mx[u]=MP(p,x),void();
        int mid=l+r>>1;
        mid>=p?upd(ls[u],l,mid,p,x):upd(rs[u],mid+1,r,p,x);
        mn[u]=Mn(mn[ls[u]],mn[rs[u]]);
        mx[u]=Mx(mx[ls[u]],mx[rs[u]]);
    }
    inline int qry(int u,int l,int r,int p){
        if(l==r)return mx[u].second;
        int mid=l+r>>1;
        return mid>=p?qry(ls[u],l,mid,p):qry(rs[u],mid+1,r,p);
    }
    inline pii qry1(int u,int l,int r,int L,int R){
        if(!u)return MP(0,0);
        if(l>=L&&r<=R)return mn[u];
        int mid=l+r>>1;pii res=MP(0,0);
        if(mid>=L)res=Mn(res,qry1(ls[u],l,mid,L,R));
        if(mid<R)res=Mn(res,qry1(rs[u],mid+1,r,L,R));
        return res;
    }
    inline pii qry2(int u,int l,int r,int L,int R){
        if(!u)return MP(0,0);
        if(l>=L&&r<=R)return mx[u];
        int mid=l+r>>1;pii res=MP(0,0);
        if(mid>=L)res=Mx(res,qry2(ls[u],l,mid,L,R));
        if(mid<R)res=Mx(res,qry2(rs[u],mid+1,r,L,R));
        return res;
    }
}M1,M2;
struct SGT{
    int mx[N<<2],tag[N<<2];
    inline int ls(int u){return u<<1;}
    inline int rs(int u){return u<<1|1;}
    inline void pd(int u){
        if(!tag[u])return;
        tag[ls(u)]+=tag[u],mx[ls(u)]+=tag[u];
        tag[rs(u)]+=tag[u],mx[rs(u)]+=tag[u];
        tag[u]=0;
    }
    inline void add(int u,int l,int r,int L,int R,int x){
        if(l>=L&&r<=R)return mx[u]+=x,tag[u]+=x,void();
        int mid=l+r>>1;pd(u);
        if(mid>=L)add(ls(u),l,mid,L,R,x);
        if(mid<R)add(rs(u),mid+1,r,L,R,x);
        mx[u]=max(mx[ls(u)],mx[rs(u)]);
    }
}sgt;
inline void ins2(int c,int p,int v){
    S2[v][c].insert(p),tot1+=(v==1);
    if(v==1)sgt.add(1,1,n,p,n,1);
    else sgt.add(1,1,n,p,n,-1);
}
inline void del2(int c,int p,int v){
    S2[v][c].erase(p),tot1-=(v==1);
    if(v==1)sgt.add(1,1,n,p,n,-1);
    else sgt.add(1,1,n,p,n,1);
}
inline void ins(int c,int p,int v){
    if(v==0){
    	while(1){
  	    	auto it=S2[1][c].lower_bound(p);
    	    if(it==S2[1][c].end()){
            	pii pp=M1.qry1(M1.rt[c],1,n,p,n);
            	if(!pp.first||pp.first>p){ins2(c,p,0);break;}
            	M1.upd(M1.rt[c],1,n,pp.second,p);
            	M2.upd(M2.rt[c],1,n,p,pp.second);
            	M2.upd(M2.rt[c],1,n,pp.first,0),p=pp.first;
        	}
        	else{
            	int pp=(*it);tot1++;
            	M1.upd(M1.rt[c],1,n,pp,p);
            	M2.upd(M2.rt[c],1,n,p,pp),del2(c,pp,1);
            	break;
        	}
    	}
    }
    else{
    	while(1){
        	if(S2[0][c].empty()||(*S2[0][c].begin())>p){
            	pii pp=M2.qry2(M2.rt[c],1,n,1,p);
            	if(!pp.second||pp.second<p){ins2(c,p,1);break;}
            	M1.upd(M1.rt[c],1,n,p,pp.first);
            	M2.upd(M2.rt[c],1,n,pp.first,p);
            	M1.upd(M1.rt[c],1,n,pp.second,0),p=pp.second;
        	}
        	else{
            	auto it=S2[0][c].lower_bound(p);int pp=(*(--it));tot1++;
            	M1.upd(M1.rt[c],1,n,p,pp);
            	M2.upd(M2.rt[c],1,n,pp,p),del2(c,pp,0);
            	break;
        	}
    	}
    }
}
inline void del(int c,int p,int v){
    auto it=S2[v][c].lower_bound(p);
    if(it!=S2[v][c].end()&&(*it)==p)return del2(c,p,v),void();
    tot1--;
    if(v==0){
        int pp=M2.qry(M2.rt[c],1,n,p);
        M1.upd(M1.rt[c],1,n,pp,0);
        M2.upd(M2.rt[c],1,n,p,0),ins(c,pp,1);
    }
    else{
        int pp=M1.qry(M1.rt[c],1,n,p);
        M1.upd(M1.rt[c],1,n,p,0);
        M2.upd(M2.rt[c],1,n,pp,0),ins(c,pp,0);
    }
}
inline void out(){
    printf("%d\n",tot1-max(0,sgt.mx[1]));
}
int main(){
    in(n),in(m);
    for(int i=1;i<=n;i++)in(a[i]);
    for(int i=1;i<=n;i++)in(b[i]);
    for(int i=1;i<=n;i++)ins(a[i],i,b[i]);
    for(out();m;m--){
        int x,y,z;in(x),in(y),in(z);
        del(a[x],x,b[x]),a[x]=y,b[x]=z,ins(a[x],x,b[x]),out();
    }
    return 0;
}
```
