# Statement
忽略操作的顺序，得到一版简化题意。

给定一棵 $N$ 个点的树，你可以在节点 $u$ 以 $a_u$ 的单价购入水果，以 $b_u$ 的单价售出苹果。如果 $a_u=-1$ ，则表示该点无法购入。苹果的运输规则如下，对于每一条树边，你可以选择流量 $w'\le w(u,v) $，把 $w'$ 单位的水果从 $u$ 运输到 $v$ ，每条树边只能以某一方向操作一次。

初始时 $1$ 号节点有 $c$ 个水果。

# Solution

设 $r_u$ 表示 $u$ 点的净购入水果量，$e_u$ 表示 $u$ 初始拥有的水果数（或传送给根节点的水果数）。

有 $e_u=(\sum_{v\in son(x)} e_v )+r_u$ 。设 $u\to v$ 的边权为 $w_v$ 则有 $-w_v \le e_v\le +w_v$ 。

设计状态 $f(u,e_u)$ 维护上述条件下的最优解。设 $g(x)$ 表示净购入 $x$ 个水果的净赚。则有 $g(x<0)=-a_ux$ ，$g(x>0)=b_ux$ 。

和 $f(v)$ 依次进行 $(\max,+)$ 卷积，得到一个 $O(nV)$ 的做法。

不难发现 $\forall b_i>a_i$ 时，答案是无限大，先判掉。

分析 $g(x)$ 的性质：它是一个分段一次函数，又因为 $b_i\le a_i$ ，它显然是一个上凸壳。进而合并得到的 $f(u)$ 也是一只上凸壳，因此考虑用数据结构维护 $f(u)$ 。

不妨使用平衡树维护凸壳的所有边向量 $(d_x,d_y)$ ，按斜率大小 $\frac{d_y}{d_x}$ 排序，并记录对于每一个凸壳的起始位置、终止位置的横纵坐标。由**闵可夫斯基和**的结论：两个上凸壳的 $(\max,+)$ 卷积就是他们边向量的并集，可以对边向量作 dsu on tree。而起点、终点坐标直接累加即可。最后计算出 $f(u)$ 时，我们只能将它的 $[-w_u,+w_u]$ 区间转移给父亲节点，因此需要裁剪掉凸壳中 $<-w_u$ 和 $>w_u$ 的部分，请注意实现。

时间复杂度为 $O(n\log^2 n)$ 。

# Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,r,l) for(int i=(r);i>=(l);--i)
const int NR=3e5+5,inf=1e12+7;
int n,c,u,v,w,dad[NR],p[NR];
int W[NR];
int a[NR],b[NR];
struct vec {
	int dx,dy,L;
	bool operator<(const vec &a) const{ return L>a.L; }	
};
struct Hull {
	int Mnx,Mny,Mxx,Mxy;
	int sz;
	multiset<vec>S;
	void turner(int w,int a,int b) {
		Mnx=-w,Mny=-w*a,sz=2;Mxx=w,Mxy=w*b;
		S.insert((vec){w,w*a,a}),S.insert((vec){w,w*b,b});
	}
	void Keep(int L,int R) {
		int sum=Mnx,sum2=Mny;
		if(sum<L)
		while(!S.empty()){
			auto it=S.begin();
			sum+=it->dx;sum2+=it->dy;
			vec u=(*it);
			S.erase(it);
			if(sum>=L) {
				S.insert({sum-L,(sum-L)*u.L,u.L});
				Mnx=L;
				Mny=sum2-u.L*(sum-L);
				break;
			}
		}
		sum=Mxx;sum2=Mxy;
		if(sum>R&&R!=inf)
		while(!S.empty()) {
			auto it=S.end();--it;
			sum-=it->dx;sum2-=it->dy;
			vec u=(*it);
			S.erase(it);
			if(sum<=R){
				S.insert({R-sum,(R-sum)*u.L,u.L});
				Mxx=R;
				Mxy=sum2+u.L*(R-sum);
				break;
			}
		}
	} 
}T[NR];
void Insert(Hull &x,Hull &y) {
	y.Mnx+=x.Mnx,y.Mny+=x.Mny,y.Mxx+=x.Mxx,y.Mxy+=x.Mxy;y.sz+=x.sz;
	for(vec u:x.S) y.S.insert(u);
}
int pre[NR<<1],to[NR<<1],h[NR],ecnt=0,val[NR<<1];
void newedge(int x,int y,int z) {
	to[++ecnt]=y;
	val[ecnt]=z;
	pre[ecnt]=h[x];
	h[x]=ecnt;	
}
void Dfs(int u=1) {
	if(a[u]!=-1)T[u].turner(inf,a[u],b[u]);
	else {
		T[u].Mnx=0;T[u].Mny=0;T[u].sz=2;
		T[u].Mxx=inf,T[u].Mxy=b[u]*inf;
		T[u].S.insert({T[u].Mxx,T[u].Mxy,b[u]});
	}
	p[u]=u;
	for(int i=h[u];i;i=pre[i]) {
		int v=to[i];
		if(v^dad[u]) {
			dad[v]=u;W[v]=val[i];Dfs(v);
			if(T[p[u]].sz<T[p[v]].sz) Insert(T[p[u]],T[p[v]]),p[u]=p[v];
			else Insert(T[p[v]],T[p[u]]);
		}
	}
	T[p[u]].Keep(-W[u],W[u]);
}
signed main() {
	cin>>n>>c;
	rep(i,1,n) 
		cin>>a[i];
	W[1]=inf;
	rep(i,1,n) {
		cin>>b[i];
		if(b[i]>a[i]&&a[i]!=-1) {cout<<-1;return 0;}
	}
	rep(i,2,n) {
		cin>>u>>v>>w;
		newedge(u,v,w);
		newedge(v,u,w);
	}
	Dfs();
	T[p[1]].Keep(c,c+1);
	cout<<T[p[1]].Mny;
	return 0;
}
```
