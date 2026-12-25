先不考虑蛋求每个区间的贡献，容易考虑二维前缀和，注意到每个种类的点数足够小，所以直接枚举 $2^S$ 种选取情况容斥即可。

再考虑蛋，只需对每个区间求出其贡献消失的时刻，形如一个二维矩形最小值，扫描线标记永久化挂 `set` 维护即可。

最后再对时间轴扫描线并处理回答，显然权值不超过 $m$ 放线段树上维护区间和就做完了。

```cpp
const int N=2505,M=1e5+5;

int n,k,m;
int s[M];vec<pii> vs[M];

int val[N][N];
il void add(int lx,int ly,int rx,int ry,int v){
	if(lx>rx||ly>ry)return;
	val[lx][ly]+=v,val[lx][ry+1]-=v,val[rx+1][ly]-=v,val[rx+1][ry+1]+=v;
}

int q,tm;
struct node{
	int x,y,t;
}ns[M];
struct qode{
	int t,v;
}qs[M];
vec<int> ds[N];

namespace s1{
	set<pii> st[N<<2];int dat[N<<2];
	void build(int x=1,int l=1,int r=n){
		dat[x]=tm+1;
		if(l==r)return;
		int m=l+r>>1;build(x<<1,l,m),build(x<<1|1,m+1,r);
	}
	void insert(int lq,int rq,pii v,int x=1,int l=1,int r=n){
		if(lq<=l&&r<=rq)return st[x].insert(v),dat[x]=st[x].begin()->fir,void();
		int m=l+r>>1;
		if(lq<=m)insert(lq,rq,v,x<<1,l,m);
		if(m<rq)insert(lq,rq,v,x<<1|1,m+1,r);
	}
	void erase(int lq,int rq,pii v,int x=1,int l=1,int r=n){
		if(lq<=l&&r<=rq)return st[x].erase(v),dat[x]=st[x].size()?st[x].begin()->fir:tm+1,void();
		int m=l+r>>1;
		if(lq<=m)erase(lq,rq,v,x<<1,l,m);
		if(m<rq)erase(lq,rq,v,x<<1|1,m+1,r);
	}
	int query(int k,int x=1,int l=1,int r=n){
		if(l==r)return dat[x];
		int m=l+r>>1,res=k<=m?query(k,x<<1,l,m):query(k,x<<1|1,m+1,r);
		return chmin(res,dat[x]);
	}
}
int tim[N][N];
vec<pii> vt[M];
namespace s2{
	int dat[M<<2];
	void modify(int k,int v,int x=1,int l=0,int r=m){
		if(l==r)return dat[x]+=v,void();
		int m=l+r>>1;k<=m?modify(k,v,x<<1,l,m):modify(k,v,x<<1|1,m+1,r);
		dat[x]=dat[x<<1]+dat[x<<1|1];
	}
	int query(int lq,int rq,int x=1,int l=0,int r=m){
		if(lq<=l&&r<=rq)return dat[x];
		int m=l+r>>1,res=0;
		if(lq<=m)res+=query(lq,rq,x<<1,l,m);
		if(m<rq)res+=query(lq,rq,x<<1|1,m+1,r);
		return res;
	}
}

void INIT(){}
void MAIN(){
	read(n,k,m);
	rep(i,1,m){read(s[i]);vs[i].resize(s[i]);repl(j,0,s[i])read(vs[i][j].fir,vs[i][j].sec);}
	rep(i,1,m){
		repl(S,1,1<<s[i]){
			int lx=n+1,ly=n+1,rx=0,ry=0;
			repl(j,0,s[i])if(S>>j&1)
				chmin(lx,vs[i][j].fir),chmax(rx,vs[i][j].fir),chmin(ly,vs[i][j].sec),chmax(ry,vs[i][j].sec);
			if(rx-lx+1>k||ry-ly+1>k)continue;
			add(max(rx-k+1,1),max(ry-k+1,1),min(lx,n-k+1),min(ly,n-k+1),__builtin_popcount(S)&1?1:-1);
		}
	}
	rep(i,1,n)rep(j,1,n)val[i][j]+=val[i-1][j]+val[i][j-1]-val[i-1][j-1];
	int tq;read(tq);
	rep(i,1,tq){
		int op;read(op);
		if(op==1)++tm,read(ns[tm].x,ns[tm].y),ns[tm].t=tm,ds[ns[tm].x].pub(tm);
		else ++q,read(qs[q].v),qs[q].t=tm;
	}
	s1::build();
	repl(x,1,k)for(auto i:ds[x])s1::insert(max(1,ns[i].y-k+1),ns[i].y,{ns[i].t,i});
	rep(x,1,n-k+1){
		for(auto i:ds[x+k-1])s1::insert(max(1,ns[i].y-k+1),ns[i].y,{ns[i].t,i});
		for(auto i:ds[x-1])s1::erase(max(1,ns[i].y-k+1),ns[i].y,{ns[i].t,i});
		rep(y,1,n-k+1)tim[x][y]=s1::query(y);
	}
	flt tmf=0;
	rep(x,1,n-k+1)rep(y,1,n-k+1)s2::modify(val[x][y],1),vt[tim[x][y]].pub(x,y),tmf+=1;
	int j=0;rep(i,1,q){
		while(j<qs[i].t){++j;for(auto [x,y]:vt[j])s2::modify(val[x][y],-1);}
		cout<<(qs[i].v>m?0.:s2::query(qs[i].v,m)/tmf)<<"\n";
	}
}
```
