很不牛的双 $\log$ 做法。

---

考虑每个图形，若起点和终点都在图形内部或外部，那么一定会经过它的边偶数次，对答案没有贡献。

可以统计出包含起点的所有图形的贡献，对终点同样处理。这样讲它们异或起来后被同一个图形包含的贡献就会抵消。

考虑怎么判断点再图形内部，计算几何中的常用方法是射线法：

> 以要判断的点为端点引一条射线，若与图形相交奇数次则在其内部，否则在其外部。

不难发现我们不统计的贡献是交偶数次的情况，而一个数异或偶数次刚好抵消。因此可以将图形拆成若干条边（圆拆成上半弧和下半弧），射线穿过某条边时异或上它的权值即可。

射线的方向可以任选，为方便选择的是 $y$ 轴负方向。

这样相交的边就是 $x$ 轴跨过点的 $x$ 坐标，且在对应 $x$ 位置上 $y$ 值大于它的所有边。

---

考虑上数据结构维护它。

先给 $x$ 轴上棵线段树，线段树上每个表示 $[l,r]$ 区间的点开个 `vector` 存下所有 $x$ 坐标包含该区间的边。由于坐标是实数要预先离散化，注意离散化时要加入询问的点。

存完之后给区间按中点处的值排序，这样一个点引的射线会相交的边就是对应 $y$ 坐标小于它的边。

这一定是一个前缀，维护前缀异或和配合二分找到对应前缀可以 $\mathcal O(\log n)$ 查询线段树上一个节点的答案。

对于每一个点，与普通单点查询一样找到它对应线段树上的叶子节点，将路径上每个点的答案异或起来。时间复杂度 $\mathcal O(n\log^2 n)$。

但是还有修改操作，将前缀异或和换成树状数组即可。

---

空间上的优化：

上述做法将每个图形拆成了最多 $34$ 条边，每条边在线段树上又会存 $\mathcal O(\log n)$ 次。如果直接将边存进去的话算下来空间是不够的。~~但是这题没卡。~~

可以将每条边存入一个数组中，线段树上只存指向它的指针，这样一条边在线段树中只会占用 $8\texttt{byte}$，理论空间也没问题。

```cpp
#include<bits/stdc++.h>
#define N 100005
#define getc getchar
#define find(x) int(lower_bound(c+1,c+k+1,x)-c)
#define cmp [&](const auto &x,const auto &y){return x->val(c[mid].x)<y->val(c[mid].x);}
using namespace std;using db=double;
constexpr db eps=1e-7;vector<db>X2[N],Y2[N];
db xp[N],xq[N],yp[N],yq[N],X1[N],Y1[N],r[N];
int n,n1,n2,m,k,ans,ID[N],v1[N],v2[N],id[N],w[N];
struct Real{
	db x;Real(){}Real(db t){x=t;}
	bool operator<(const Real &t)const{return x+eps<t.x;}
	bool operator==(const Real &t)const{return abs(x-t.x)<eps;}
}c[N*35];struct Shape{int l,r,v;virtual db val(db p)const=0;};
struct Circle:Shape{
	db x,y,R;bool op;Circle(){};
	Circle(db _x,db _y,db _R,int _v,bool _op){
		x=_x,y=_y,R=_R,v=_v,op=_op,l=find(x-R)+1,r=find(x+R)-1;}
	db val(db p)const{return (op?1:-1)*sqrt(R*R-(x-p)*(x-p))+y;}
}a[N*2];
struct Polygon:Shape{
	db xl,yl,xr,yr;Polygon(){}
	Polygon(db x,db y,db a,db b,int t){
		v=t,xl=x,yl=y,xr=a,yr=b;
		if(xl>xr) swap(xl,xr),swap(yl,yr);
		l=find(xl)+1,r=find(xr)-1;
	}db val(db p)const{return (yr-yl)/(xr-xl)*(p-xl)+yl;}
};vector<Polygon>b[N];
class Fenwick{
	private:vector<int>tr;
	public:
		void resize(int n){tr.resize(n+1);}
		void upd(int p,int v){for(p++;p<tr.size();p+=p&-p) tr[p]^=v;}
		int query(int x){int res=0;for(x++;x;x&=x-1) res^=tr[x];return res;}
};
class SGT{
	#define l(i) ((i)<<1)
	#define r(i) ((i)<<1|1)
	private:
		Fenwick Tr[N*140];
		vector<Shape*>T[N*140];
	public:
		void build(int x=1,int l=1,int r=k){
			int mid=l+r>>1;Tr[x].resize(T[x].size());
			sort(T[x].begin(),T[x].end(),cmp);
			for(int i=0;i<T[x].size();i++) Tr[x].upd(i,T[x][i]->v);
			if(l^r) build(l(x),l,mid),build(r(x),mid+1,r);
		}
		void ins(Shape* v,int x=1,int l=1,int r=k){
			if(v->l>v->r) return;if(v->l<=l&&v->r>=r)
				return T[x].emplace_back(v),void();
			int mid=l+r>>1;
			if(v->l<=mid) ins(v,l(x),l,mid);
			if(v->r>mid) ins(v,r(x),mid+1,r);
		}
		void upd(Shape* v,int val,int x=1,int l=1,int r=k){
			if(v->l>v->r) return;int mid=l+r>>1;if(v->l<=l&&v->r>=r) return 
				Tr[x].upd(lower_bound(T[x].begin(),T[x].end(),v,cmp)-T[x].begin(),val);
			if(v->l<=mid) upd(v,val,l(x),l,mid);
			if(v->r>mid) upd(v,val,r(x),mid+1,r);
		}
		int query(int p,db v,int x=1,int l=1,int r=k){
			int res=0,mid=l+r>>1;
			auto it=lower_bound(T[x].begin(),T[x].end(),v,
				[&](const Shape* x,db y){return x->val(c[p].x)<y;});
			if(it!=T[x].begin()) res^=Tr[x].query(it-T[x].begin()-1);
			if(l^r) res^=p<=mid?query(p,v,l(x),l,mid):query(p,v,r(x),mid+1,r);
			return res;
		}
}T;
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		char op;do op=getc();
		while(op^'C'&&op^'P');
		if(op=='C') 
			n1++,scanf("%lf%lf%lf%d",X1+n1,Y1+n1,r+n1,v1+n1),
			c[++k]=X1[n1]+r[n1],c[++k]=X1[n1]-r[n1],ID[i]=n1;
		else{
			int l;scanf("%d",&l),n2++;
			X2[n2].resize(l),Y2[n2].resize(l);for(int j=0;j<l;j++)
				scanf("%lf%lf",&X2[n2][j],&Y2[n2][j]),c[++k]=X2[n2][j];
			scanf("%d",v2+n2),ID[i]=-n2;
		}
	}
	for(int i=1;i<=m;i++){
		char op;do op=getc();
		while(op^'Q'&&op^'C');
		if(op=='Q') 
			scanf("%lf%lf%lf%lf",xp+i,yp+i,xq+i,yq+i),
			c[++k]=xp[i],c[++k]=xq[i];
		else scanf("%d%d",id+i,w+i);
	}sort(c+1,c+k+1),k=unique(c+1,c+k+1)-c-1;
	for(int i=1;i<=n1;i++)
		a[i]=a[i+n1]={X1[i],Y1[i],r[i],v1[i],true},
		a[i+n1].op=false,T.ins(&a[i]),T.ins(&a[i+n1]);
	for(int i=1;i<=n2;i++){
		b[i].resize(X2[i].size());for(int j=1;j<b[i].size();j++)
			b[i][j]=Polygon{X2[i][j],Y2[i][j],X2[i][j-1],Y2[i][j-1],v2[i]},T.ins(&b[i][j]);
		b[i][0]={X2[i][0],Y2[i][0],X2[i].back(),Y2[i].back(),v2[i]},T.ins(&b[i][0]);
	}T.build();for(int i=1;i<=m;i++)
		if(id[i])
			if(ID[id[i]]>0) 
				T.upd(&a[ID[id[i]]],a[ID[id[i]]].v^w[i]),a[ID[id[i]]].v=w[i],
				T.upd(&a[ID[id[i]]+n1],a[ID[id[i]]+n1].v^w[i]),a[ID[id[i]]+n1].v=w[i];
			else for(auto &p:b[-ID[id[i]]]) T.upd(&p,p.v^w[i]),p.v=w[i];
		else printf("%d\n",ans^=T.query(find(xp[i]),yp[i])^T.query(find(xq[i]),yq[i]));
	return 0;
}
```
