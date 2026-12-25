$q=5\times10^4$ 为什么我下意识认为是根号。


移项可得 $2a_y\leq a_x+a_z$，因此 $x,z$ 一定是 $[l,y-1]$ 的 $\max$ 以及 $[y+1,r]$ 的 $\max$。讨论全局最大值 $mx$ 的情况，如果有 $\ge 3$ 个，那么取这三个作为 $x,y,z$ 一定最优。若有 $2$ 个，一定是作为 $x,y$，在中间求一下最大值作为 $y$。否则问题形如：在 $[l,r]$ 中取 $x<y$ 使得 $2a_y\leq x+v$，这是对于左侧的，另一侧同理，问题类似。注意到 $x$ 一定取前缀最大值，并且 $a_x<a_y$ 时 $y$ 是 $x$ 下一个的前缀最大值。直接分块，块内信息预处理，块间暴力查询。重构和查询都要带 $\log$，总时间复杂度 $\mathcal O(n\sqrt n\log n)$。

最慢测试点 $3$ 秒左右。

赛时通过代码：

``` cpp
#include<bits/stdc++.h>
#define int long long // 他急了他急了
#define ull unsigned long long
#define ll long long
#define uint unsigned
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 2000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define dF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define lowbit(x) ((x)&(-(x)))
#define eb emplace_back
#define SZ(x) ((int)x.size())
#define all(x) x.begin(),x.end()
using namespace std;
bool ST;
template<typename T>inline void chkmax(T &x,const T &y){ x=std::max(x,y); }
template<typename T>inline void chkmin(T &x,const T &y){ x=std::min(x,y); }
const int mod=998244353,maxn=1000005;
const int B=1000,BR=maxn/B+5;
int bl[BR],br[BR],bel[maxn];
int n,zsy;
ll seq[maxn];
struct sbbbtly{
	ll a[maxn];
	struct node{
		pair<ll,int>mx,sec,tri;
		void I(){ mx=sec=tri=mkp(-inf,0); }
	};
	inline node merge(node l,node r){
		static array<pair<ll,int>,6>V;
		V[0]=l.mx,V[1]=l.sec,V[2]=l.tri,V[3]=r.mx,V[4]=r.sec,V[5]=r.tri;
		sort(all(V));
		return (node){V[5],V[4],V[3]};
	}
	#define ls (o<<1)
	#define rs (o<<1|1)
	node t[maxn<<2];
	int tag[maxn<<2],mxv[maxn<<2];
	inline void build(int o,int l,int r){
		if(l==r)return t[o].I(),mxv[o]=a[l],t[o].mx=mkp(a[l],l),void();
		int mid=(l+r)>>1;build(ls,l,mid),build(rs,mid+1,r),t[o]=merge(t[ls],t[rs]),mxv[o]=max(mxv[ls],mxv[rs]);
	}
	inline void mt(int o,int val){
		tag[o]+=val,mxv[o]+=val;
		if(t[o].mx.fi!=-inf)t[o].mx.fi+=val;
		if(t[o].sec.fi!=-inf)t[o].sec.fi+=val;
		if(t[o].tri.fi!=-inf)t[o].tri.fi+=val;
	}
	inline void pd(int o){ if(tag[o])mt(ls,tag[o]),mt(rs,tag[o]),tag[o]=0; }
	inline void update(int o,int l,int r,int ql,int qr,int val){
		if(ql<=l&&qr>=r)return mt(o,val),void();
		int mid=(l+r)>>1;pd(o);
		if(ql<=mid)update(ls,l,mid,ql,qr,val);
		if(qr>mid)update(rs,mid+1,r,ql,qr,val);
		t[o]=merge(t[ls],t[rs]),mxv[o]=max(mxv[ls],mxv[rs]);
	}
	inline node qry(int o,int l,int r,int ql,int qr){
		if(ql<=l&&qr>=r)return t[o];
		int mid=(l+r)>>1;pd(o);
		if(qr<=mid)return qry(ls,l,mid,ql,qr);
		if(ql>mid)return qry(rs,mid+1,r,ql,qr);
		return merge(qry(ls,l,mid,ql,qr),qry(rs,mid+1,r,ql,qr));
	}
	inline int qmax(int o,int l,int r,int ql,int qr){
		if(ql>qr)return -inf;
		if(ql<=l&&qr>=r)return mxv[o];
		int mid=(l+r)>>1;pd(o);
		if(qr<=mid)return qmax(ls,l,mid,ql,qr);
		if(ql>mid)return qmax(rs,mid+1,r,ql,qr);
		return max(qmax(ls,l,mid,ql,qr),qmax(rs,mid+1,r,ql,qr));
	}
	ll smtag[BR],mxb[BR],typ1[BR];
	vector<pii>V[BR],S[BR];
	inline void pushdown(int o){
		F(i,bl[o],br[o])a[i]+=smtag[o];
		smtag[o]=0;
	}
	inline void rebuild(int o){
		const int L=bl[o],R=br[o];
		static vector<int>vec;vec.clear();
		int mx=-inf;
		F(i,L,R)if(a[i]>mx)mx=a[i],vec.push_back(i);
		S[o].clear(),V[o].clear();
		vector<pair<ll,ll>>tmp;
		F(i,0,SZ(vec)-2){
			const int x=vec[i],y=vec[i+1];
			tmp.push_back(mkp(a[y]+a[y]-a[x],a[x]+a[y]));
		}
		sort(all(tmp));
		ll tmpval=-infll;
		for(auto&[x,y]:tmp)if(y>tmpval)tmpval=y,S[o].push_back(mkp(x,y));
		typ1[o]=-infll;
		F(i,0,SZ(vec)-1){
			const int x=vec[i],y=(i==SZ(vec)-1)?R:vec[i+1]-1;
			F(i,x+1,y)chkmax(typ1[o],a[i]+a[x]);
		}
		for(int i:vec)V[o].push_back(mkp(a[i],i));
		mxb[o]=a[vec.back()];
	}
	#define ga(x) (a[x]+smtag[bel[x]])
	inline ll cl(int x,int y,ll val){
		const ll vx=ga(x),vy=ga(y);ll res=-infll;
		if(vy+vy<=vx+val)res=vx+vy;
		if(x<y-1)chkmax(res,qmax(1,1,n,x+1,y-1)+vx);
		return res;
	}
	ll Q1(int l,int r,int val){
		if(l>=r)return -infll;
		ll res=-infll;
		int now=-inf,pos=l-1;
		if(bel[l]==bel[r]){
			F(i,l,r)if(ga(i)>now){
				if(pos!=l-1)chkmax(res,cl(pos,i,val));
				if(pos<i-1)chkmax(res,now+qmax(1,1,n,pos+1,i-1));
				now=ga(i),pos=i;
			}
			if(pos!=l-1&&pos<r)chkmax(res,now+qmax(1,1,n,pos+1,r));
			return res;
		}
		F(i,l,br[bel[l]])if(ga(i)>now){
			if(pos!=l-1)chkmax(res,cl(pos,i,val));
			if(pos<i-1)chkmax(res,now+qmax(1,1,n,pos+1,i-1));
			now=ga(i),pos=i;
		}
		F(i,bel[l]+1,bel[r]-1)if(mxb[i]+smtag[i]>now){
			const pii sb=mkp(now-smtag[i],inf);
			auto it=upper_bound(all(V[i]),sb);
			const int to=(*it).se;
			chkmax(res,cl(pos,to,val));
			pos=V[i].back().se,now=mxb[i]+smtag[i];
		}
		F(i,bel[l]+1,bel[r]-1){
			chkmax(res,typ1[i]+smtag[i]+smtag[i]);
			const pii sb=mkp(val-smtag[i],inf);
			auto it=upper_bound(all(S[i]),sb);
			if(it!=S[i].begin())chkmax(res,(*prev(it)).se+smtag[i]+smtag[i]);
		}
		F(i,bl[bel[r]],r)if(ga(i)>now){
			if(pos!=l-1)chkmax(res,cl(pos,i,val));
			if(pos<i-1)chkmax(res,now+qmax(1,1,n,pos+1,i-1));
			now=ga(i),pos=i;
		}
		if(pos!=l-1&&pos<r)chkmax(res,now+qmax(1,1,n,pos+1,r));
		return res;
	}
	inline ll Query(int l,int r){
		if(r-l<=1)return -infll;
		const node info=qry(1,1,n,l,r);
		if(info.mx.fi==info.tri.fi)return info.mx.fi*3;
		ll res=-infll;
		int p=info.mx.se,q=info.mx.se;
		if(info.mx.fi==info.sec.fi){
			chkmin(p,info.sec.se),chkmax(q,info.sec.se);
			if(p+1<q)chkmax(res,qry(1,1,n,p+1,q-1).mx.fi+(ll)info.mx.fi+(ll)info.sec.fi);
		}
		chkmax(res,Q1(l,p-1,info.mx.fi)+info.mx.fi);
		return res;
	}
	inline void Update(int l,int r,int x){
		update(1,1,n,l,r,x);
		if(bel[l]==bel[r]){
			pushdown(bel[l]);
			F(i,l,r)a[i]+=x;
			rebuild(bel[l]);
			return;
		}
		pushdown(bel[l]),pushdown(bel[r]);
		F(i,l,br[bel[l]])a[i]+=x;
		F(i,bl[bel[r]],r)a[i]+=x;
		rebuild(bel[r]),rebuild(bel[l]);
		F(i,bel[l]+1,bel[r]-1)smtag[i]+=x;
	}
	inline void init(){
		build(1,1,n);
		F(i,1,bel[n])rebuild(i);
	}
}lef,rig;
void solve(){
	cin>>n>>zsy;
	F(i,1,n)cin>>seq[i],lef.a[i]=rig.a[n-i+1]=seq[i];
	F(i,1,n)bel[i]=(i-1)/B+1,br[bel[i]]=i;
	dF(i,n,1)bl[bel[i]]=i;
	lef.init(),rig.init();
	F(_,1,zsy){
		int op,l,r;cin>>op>>l>>r;
		if(op==1){
			ll res=max(lef.Query(l,r),rig.Query(n-r+1,n-l+1));
			if(res<(-4e9))cout<<"No\n";
			else cout<<res<<'\n';
		}
		else{
			int x;cin>>x;
			lef.Update(l,r,x),rig.Update(n-r+1,n-l+1,x);
		}
	}
}
bool ED;
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int zsy=1;
	F(____,1,zsy)solve();
	cerr<<"time used: "<<(double)clock()/CLOCKS_PER_SEC<<endl;
	cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<" MB"<<endl;
}
// g++ 20251025_t4.cpp -o a -std=c++14 -O2
```
