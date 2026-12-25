对于完全图最小生成树的问题，一般的 Kruskal 无法解决，我们需要使用只与点数 $n$ 相关的 [Boruvka](https://oi-wiki.org/graph/mst/#boruvka-%E7%AE%97%E6%B3%95) 算法。

大致过程为：最初每个点单独是一个连通块，每次从现有的连通块中找到与当前联通块边权最小的相连，这样每次遍历所有连通块再合并连通块个数至少减半，因此复杂度为 $O(m \log n)$。

发现复杂度中有 $m$ 的原因是正常图中边权与相连的两点无关，而这个完全图中边权依赖于点权，可以优化找距离最近的连通块的过程。

求每一个点曼哈顿距离最近的点，考虑左下角的点只需维护 $x_i+y_i$ 的最大值，因此按点的 $x_i$ 升序排列，用树状数组维护即可，而其余的点可以通过变换 $x_i$ 或 $y_i$ 的正负来转化为相同问题。

但本题中还有连通块的限制，此时只维护最大值就不行了，还要维护最大值所属的连通块与最大值不同一联通块的 $x_i+y_i$ 的次小值，这样查询的点与最大值同属一个连通块时，选用次小值即可。

这样每次找最近的连通块的过程就由 $O(m)$ 优化到了 $O(n\log n)$，总复杂度 $O(n \log^2 n)$。


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=200010,inf=0x3f3f3f3f3f3f3f3f;
int n,m,fr[N],f[N],s[N],b[N];
queue <pair<int,int> > q;
struct point{
	int x,y,i;
}a[N];
int find(int p){	
	return (f[p]==p?p:f[p]=find(f[p]));
}
struct node{
	int v,i;
	void init(){
		v=-inf,i=0;
	}
	bool operator >(const node &_a)const{
		return v>=_a.v;
	}
}c[N][2],e[N];
void merge(int u,int v){
	u=find(u),v=find(v);
	if(s[u]<s[v]) swap(u,v);
	s[u]+=s[v],f[v]=u;
}
bool id(node _a,node _b){
	return find(_a.i)==find(_b.i);
}
int lowbit(int x){
	return x&-x;
}
void upd(int p,int i){
	node k=(node){b[a[i].y]+a[i].x,a[i].i};
	while(p<=m){
		if(k>c[p][0]){
			if(!id(k,c[p][0])) c[p][1]=c[p][0];
			c[p][0]=k;
		}
		else if(!id(k,c[p][0])&&k>c[p][1]) c[p][1]=k;
		p+=lowbit(p);
	}
}
node query(int p,int i){
	node sum;sum.init();
	while(p){
		node x=(find(c[p][0].i)==i?c[p][1]:c[p][0]);
		sum=(x>sum?x:sum);
		p-=lowbit(p);
	}
	return sum;
}
void solve(){
	for(int i=1;i<=m;i++) c[i][0].init(),c[i][1].init();
	for(int i=1;i<=n;i++){
		int id=a[i].i;
		node k=query(a[i].y,find(id));
		k.v=llabs(b[a[i].y]+a[i].x-k.v);
		if(e[find(id)]>k&&k.i) e[find(id)]=k,fr[find(id)]=id;
		upd(a[i].y,i);
	}
}
bool cmp_x(point _a,point _b){
	return _a.x<_b.x;
}
void solve_x(){
	solve(); 
	for(int i=1;i<=n;i++) a[i].x=-a[i].x;
	reverse(a+1,a+1+n);
} 
void solve_y(){
	solve();
	for(int i=1;i<=n;i++) a[i].y=m-a[i].y+1;
	for(int i=1;i<=m;i++) b[i]=-b[i];
	reverse(b+1,b+1+m);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y;
		a[i].i=i,b[i]=a[i].y;
		f[i]=i,s[i]=1;
	}
	sort(b+1,b+1+n);
	m=unique(b+1,b+1+n)-b-1;
	for(int i=1;i<=n;i++) a[i].y=lower_bound(b+1,b+1+m,a[i].y)-b;
	sort(a+1,a+1+n,cmp_x);
	int sum=0;
	while(1){
		for(int i=1;i<=n;i++) e[i]=(node){inf,0};
		for(int i=0;i<2;i++) solve_x(),solve_y();
		for(int i=1;i<=n;i++){
			int id=a[i].i;
			if(!e[id].i||find(e[id].i)==find(id)) continue;
			merge(id,e[id].i),q.push({fr[id],e[id].i});
			sum+=e[id].v;
			fr[id]=0;
		}
		if(q.size()==n-1) break;
	}
	cout<<sum<<"\n";
	while(q.size()){
		cout<<q.front().first<<" "<<q.front().second<<"\n";
		q.pop();
	}
	return 0;
}
```

常数过大，使用 C++98 开 O2 才卡过。
