模板题。

特殊图 MST，考虑 Boruvka 算法。算法流程为：
- 初始每个点是一个连通块。
- 接下来进行若干轮：
	- 求出每一个连通块与其它连通块之间的边权最小的边。
   - 将这些边加入最小生成树。
- 重复直到只剩一个连通块。

由于每一轮连通块数量必定除以 $2$，所以只会执行 $O(\log n)$ 轮。

那么相当于再给每个线段指定一个颜色 $c_i$，对每个 $i$ 求出一个 $j$，使得其满足 $[l_i,r_i]$ 与 $[l_j,r_j]$ 相交且 $c_i\ne c_j$ 且 $a_j+|b_i-b_j|$ 最小。拆掉绝对值，那么会加上一维对 $b$ 的限制；而 $c$ 不同的限制只需要同时维护 $c$ 不同的次小值。如果直接做三维偏序复杂度就去到 $\log^3$ 了，肯定是过不去的。

考虑扫描线，那么我们需要对一条线段求出它在的这段时间内的所有出现过的线段的信息。那么在插入的时候求一下当前存在的线段的信息，并且用新插入的这条线段更新当前存在的所有线段的信息，在删除时取出该信息。这样我们就对每个线段求出了与其相交的所有线段的信息，可以手玩验证正确性。

上述过程可以用线段树处理，将每条线段在其对应的 $b$ 处维护，不向空子树内下传标记即可。

时间复杂度 $O(n\log^2n)$，需要精细实现，花了非常久卡常之后擦着时限通过了本题。

注意清空、无解、离散化等问题。

核心代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
//read()
#define pii pair<int,int>
#define mpr make_pair
#define fir first
#define sec second
const int N=2e5+10,INF=1e9;
int n,l[N],r[N],a[N],b[N],d[N],fa[N],bel[N];
pii c[N],w[N];
vector<int>ins[N],del[N];
ll ans;
struct node{
	int a,ta,b,tb;
	node(){ a=b=INF,ta=tb=-1; }
	node(int x,int tx){ a=x,ta=tx,b=INF,tb=-1; }
	node(int x,int tx,int y,int ty){ a=x,ta=tx,b=y,tb=ty; }
	inline friend node operator+(const node &A,const node &B){
		node a=A,b=B;
		node c;
		if(a.a>b.a) swap(a,b);
		c.a=a.a,c.ta=a.ta;
		if(a.b<=b.a||b.ta==a.ta&&a.b<=b.b) c.b=a.b,c.tb=a.tb;
		else if(b.ta!=a.ta) c.b=b.a,c.tb=b.ta;
		else c.b=b.b,c.tb=b.tb;
		return c;
	}
	inline void add(int v){
		if(ta!=-1) a+=v;
		if(tb!=-1) b+=v;
	}
};
struct Segment_Tree{
	#define ls (rt<<1)
	#define rs (rt<<1|1)
	node res[N<<2],tag[N<<2];
	inline void pushup(int rt){
		res[rt]=res[ls]+res[rs];
	}
	inline void pushtag(int rt,node v){
		if(res[rt].ta==-1) return ;
		tag[rt]=tag[rt]+v;
	}
	inline void pushdown(int rt){
		if(tag[rt].ta!=-1){
			pushtag(ls,tag[rt]);
			pushtag(rs,tag[rt]);
			tag[rt]=node();
		}
	}
	inline void build(int rt,int l,int r){
		res[rt]=tag[rt]=node();
		if(l==r) return ;
		int mid=l+r>>1;
		build(ls,l,mid),build(rs,mid+1,r); 
	}
	inline node query(int rt,int l,int r,int p){
		if(l==r) return tag[rt];
		pushdown(rt);
		int mid=l+r>>1;
		if(p<=mid) return query(ls,l,mid,p);
		else return query(rs,mid+1,r,p);
	}
	inline node query(int rt,int l,int r,int L,int R){
		if(L>R||res[rt].ta==-1) return node();
		if(L<=l&&r<=R) return res[rt];
		pushdown(rt);
		int mid=l+r>>1;
		node res;
		if(L<=mid) res=res+query(ls,l,mid,L,R);
		if(R>mid) res=res+query(rs,mid+1,r,L,R);
		return res;
	}
	inline void modify(int rt,int l,int r,int p,node v){
		if(l==r){
			res[rt]=v;
			return ;
		}
		pushdown(rt);
		int mid=l+r>>1;
		if(p<=mid) modify(ls,l,mid,p,v);
		else modify(rs,mid+1,r,p,v);
		pushup(rt);
	}
	inline void modify(int rt,int l,int r,int L,int R,node v){
		if(res[rt].ta==-1) return ;
		if(L<=l&&r<=R) return pushtag(rt,v);
		pushdown(rt);
		int mid=l+r>>1;
		if(L<=mid) modify(ls,l,mid,L,R,v);
		if(R>mid) modify(rs,mid+1,r,L,R,v);
		//pushup(rt);
	}
}T1,T2;
inline int find(int x){ return x==fa[x]?x:fa[x]=find(fa[x]); }
inline void unnion(int x,int y,int w){
	int u=find(x),v=find(y);
	if(u==v) return ;
	fa[u]=v,ans+=w;
}
/*
T1 维护 a_p-d_{b_p}
T2 维护 a_p+d_{b_p} 
*/
int main(){
	int QT=read();
	while(QT--){
		n=read(),ans=0;
		vector<int>vec;
		for(int i=1;i<=n;i++)
			l[i]=read(),r[i]=read(),a[i]=read(),b[i]=read(),
			c[i]=mpr(b[i],i),vec.push_back(l[i]),vec.push_back(r[i]);
		sort(c+1,c+n+1);
		sort(vec.begin(),vec.end());
		vec.erase(unique(vec.begin(),vec.end()),vec.end());
		int lc=vec.size();
		for(int i=1;i<=n;i++)
			fa[i]=i,b[i]=lower_bound(c+1,c+n+1,mpr(b[i],i))-c,d[i]=c[i].fir,
			l[i]=lower_bound(vec.begin(),vec.end(),l[i])-vec.begin()+1,
			r[i]=lower_bound(vec.begin(),vec.end(),r[i])-vec.begin()+1;
		for(int i=1;i<=n;i++)
			ins[l[i]].push_back(i),del[r[i]].push_back(i);
		for(int i=1;i<=n;i++)
			w[i]=mpr(INF,-1);
		bool fl=0;
		for(int i=1,s=0;i<lc;i++){
			s+=ins[i].size()-del[i].size();
			if(!s) fl=1,ans=-1; 
		}
		if(!fl){
			while(1){
				int bc=0;
				for(int i=1;i<=n;i++)
					bel[i]=find(i),bc+=bel[i]==i;
				if(bc==1) break;
//				printf("%d\n",bc);
				T1.build(1,1,n),T2.build(1,1,n);
				for(int i=1;i<=lc;i++){
					for(auto p:ins[i]){
						node t1=T1.query(1,1,n,1,b[p]),t2=T2.query(1,1,n,b[p],n);
						t1.add(a[p]+d[b[p]]),t2.add(a[p]-d[b[p]]);
						node tp=t1+t2;
						pii res;
						if(tp.ta==bel[p]) res=mpr(tp.b,tp.tb);
						else res=mpr(tp.a,tp.ta);
	//					printf("ins %d %d (%d,%d)\n",p,bel[p],res.fir,res.sec);
						if(res.sec!=-1) w[bel[p]]=min(w[bel[p]],res);
						T1.modify(1,1,n,1,b[p],node(a[p]+d[b[p]],bel[p]));
						T2.modify(1,1,n,b[p],n,node(a[p]-d[b[p]],bel[p]));
						T1.modify(1,1,n,b[p],node(a[p]-d[b[p]],bel[p]));
						T2.modify(1,1,n,b[p],node(a[p]+d[b[p]],bel[p]));
					}
					for(auto p:del[i]){
						node t1=T1.query(1,1,n,b[p]),t2=T2.query(1,1,n,b[p]);
						t1.add(a[p]-d[b[p]]),t2.add(a[p]+d[b[p]]);
						node tp=t1+t2;
						pii res;
						if(tp.ta==bel[p]) res=mpr(tp.b,tp.tb);
						else res=mpr(tp.a,tp.ta);
	//					printf("del %d %d (%d,%d)\n",p,bel[p],res.fir,res.sec);
						if(res.sec!=-1) w[bel[p]]=min(w[bel[p]],res);
						T1.modify(1,1,n,b[p],node());
						T2.modify(1,1,n,b[p],node());
					}
				}
				for(int i=1;i<=n;i++)
					if(bel[i]==i)
						unnion(i,w[i].sec,w[i].fir);
				for(int i=1;i<=n;i++)
					w[i]=mpr(INF,-1);
			}
		}
		write(ans),putc('\n');
		for(int i=1;i<=lc;i++)
			ins[i].clear(),del[i].clear(),bel[i]=0;
	}
	flush();
}
```
