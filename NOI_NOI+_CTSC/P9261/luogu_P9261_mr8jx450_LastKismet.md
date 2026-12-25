关心值域序列，扫描线扫 $r$，动态维护所有 $l$ 的连续段个数，然后维护一下区间前 $k$ 小即可，容易线段树实现。

考虑更新，插入位置对于连续段个数的影响其实只在于其上（或下）、左、右三个邻点原先的存在情况和连通情况，若存在或连通必然是在一个前缀左端点，故而可以做成常数次区间加。

存在是平凡的，考虑判定连通。形如对每一个右端点 $r$，常数次询问，每次给定两个点，问使他们连通的最大左端点。你发现行数只有 $2$，破环成链，相当于查询一个区间左右端点连通的最大左端点值，你对每个区间维护左端点上、下和右端点上、下四种情况的答案，合并直接 $O(2^3)$ 枚举两个区间的端点情况，要求中间拼合部分一致，容易线段树实现。

给出代码在连通性判定部分写了一些冗余的分讨。

```cpp
const int N=3e5+5,M=6e5+5,K=11;

int n,k,m;
int a[3][N];
pii plc[M];

struct node{
    int v[11],c[11];
    node(){rep(i,1,10)v[i]=inf,c[i]=0;}
    void operator+=(int dv){
        rep(i,1,k)if(v[i]<inf)v[i]+=dv;
    }
    friend node merge(node a,node b){
        int ita=1,itb=1;
        node c;
        rep(i,1,k){
            if(a.v[ita]<b.v[itb])c.v[i]=a.v[ita],c.c[i]=a.c[ita],++ita;
            else if(a.v[ita]>b.v[itb])c.v[i]=b.v[itb],c.c[i]=b.c[itb],++itb;
            else c.v[i]=a.v[ita],c.c[i]=a.c[ita]+b.c[itb],++ita,++itb;
        }
		return c;
    }
}dat[M<<2];int laz[M<<2];
void build(int x=1,int l=1,int r=m){
	if(l==r)return dat[x].v[1]=0,dat[x].c[1]=1,void();
	int m=l+r>>1;build(x<<1,l,m),build(x<<1|1,m+1,r);
	dat[x]=merge(dat[x<<1],dat[x<<1|1]);
}
il void push(int x){
	if(!laz[x])return;
	dat[x<<1]+=laz[x],laz[x<<1]+=laz[x];
	dat[x<<1|1]+=laz[x],laz[x<<1|1]+=laz[x];
	laz[x]=0;
}
void modify(int lq,int rq,int v,int x=1,int l=1,int r=m){
	if(lq>rq)return;
	if(lq<=l&&r<=rq)return dat[x]+=v,laz[x]+=v,void();
	int m=l+r>>1;push(x);
	if(lq<=m)modify(lq,rq,v,x<<1,l,m);
	if(m<rq)modify(lq,rq,v,x<<1|1,m+1,r);
	dat[x]=merge(dat[x<<1],dat[x<<1|1]);
}
node query(int lq,int rq,int x=1,int l=1,int r=m){
	if(lq<=l&&r<=rq)return dat[x];
	int m=l+r>>1;push(x);node res;
	if(lq<=m)res=merge(res,query(lq,rq,x<<1,l,m));
	if(m<rq)res=merge(res,query(lq,rq,x<<1|1,m+1,r));
	return res;
}

namespace s1{
	struct node{
		int v[2][2];
		node(){rep(i,0,1)rep(j,0,1)v[i][j]=0;}
		auto operator[](int x){return v[x];}
		friend node merge(node a,node b){
			node c;
			rep(i,0,1)rep(j,0,1)rep(k,0,1)chmax(c[i][j],min(a[i][k],b[k][j]));
			return c;
		}
	}dat[M<<2];
	void modify(int k,int i,int v,int x=1,int l=1,int r=m){
		if(l==r){
			dat[x][i][i]=v;
			dat[x][i^1][i]=dat[x][i][i^1]=dat[x][i^1][i^1];
			return;
		}
		int m=l+r>>1;
		k<=m?modify(k,i,v,x<<1,l,m):modify(k,i,v,x<<1|1,m+1,r);
		dat[x]=merge(dat[x<<1],dat[x<<1|1]);
	}
	node query(int lq,int rq,int x=1,int l=1,int r=m){
		if(lq<=l&&r<=rq)return dat[x];
		int m=l+r>>1;
		if(rq<=m)return query(lq,rq,x<<1,l,m);
		if(m<lq)return query(lq,rq,x<<1|1,m+1,r);
		return merge(query(lq,rq,x<<1,l,m),query(lq,rq,x<<1|1,m+1,r));
	}
	int Query(int a,int b){
		swap(a,b);
		auto [xa,ya]=plc[a];--xa;
		auto [xb,yb]=plc[b];--xb;
		if(ya>yb)yb+=n;
		node res=query(ya,yb);
		return res[xa][xb];
	}
}

ll ans[K];

void INIT(){}
void MAIN(){
	read(n,k);m=n<<1;
    rep(i,1,2)rep(j,1,n)read(a[i][j]),plc[a[i][j]]={i,j};
	build();
	rep(i,1,m){
		auto [x,y]=plc[i];
		int lt=a[x][y-1>=1?y-1:n],rt=a[x][y+1<=n?y+1:1],ut=a[3-x][y];
		int lu=a[3-x][y-1>=1?y-1:n],ru=a[3-x][y+1<=n?y+1:1];
		modify(max({lt<=i?lt+1:1,rt<=i?rt+1:1,ut<=i?ut+1:1}),i,1);//0
		int tma=s1::Query(lt,ut);
		modify(max({lu<=i?lu+1:1,rt<=i?rt+1:1,tma+1}),min({lt<=i?lt:0,ut<=i?ut:0,i}),-1);//l&u
		int tmb=s1::Query(lt,rt);
		modify(max({ut<=i?ut+1:1,tmb+1}),min({lt<=i?lt:0,rt<=i?rt:0,i}),-1);//l&r
		int tmc=s1::Query(ut,rt);
		modify(max({ru<=i?ru+1:1,lt<=i?lt+1:1,tmc+1}),min({rt<=i?rt:0,ut<=i?ut:0,i}),-1);//u&r
		modify(max({ru<=i?ru+1:1,lu<=i?lu+1:1,tmb+1}),min({lt<=i?lt:0,rt<=i?rt:0,ut<=i?ut:0}),-2);//l&u&r
		modify(max({ru<=i?ru+1:1,lu<=i?lu+1:1}),min({lt<=i?lt:0,rt<=i?rt:0,ut<=i?ut:0,tmb}),-1);//l&u&r
		modify(max({ru<=i?ru+1:1,tmb+1}),min({lt<=i?lt:0,ut<=i?ut:0,lu<=i?lu:0,rt<=i?rt:0}),-1);//lu&r
		modify(max({lu<=i?lu+1:1,tmb+1}),min({lt<=i?lt:0,ut<=i?ut:0,rt<=i?rt:0,ru<=i?ru:0}),-1);//ru&l
		node res=query(1,i);
		rep(i,1,k)if(res.v[i]<=k)ans[res.v[i]]+=res.c[i];
		s1::modify(y,x-1,i),s1::modify(y+n,x-1,i);
	}
	rep(i,1,k)put(ans[i],0);
}
```
