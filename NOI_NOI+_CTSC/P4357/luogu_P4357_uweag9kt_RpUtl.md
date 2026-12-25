写篇题解？貌似这个题以前都是写 KDT 的。

平面内的最远点对问题是建出凸包，然后旋转卡壳算法求。本题要求出 $k$ 远点对。

一个比较简单的想法是跑 $k$ 次旋转卡壳，每次扔掉最远点对，这个算法显然是错误的，会漏掉一些可能的决策，比如先后跑出了 $(a,b),(c,d)$ 两个最远点对，但是可能 $(b,c)$ 比 $(c,d)$ 更远。

转化思路，每次求出最远点对 $(a,b)$ 后，把所有和 $a,b$ 相关的决策都列为可能的决策，然后删掉 $a,b$。跑 $k$ 次旋转卡壳后，求出所有可能决策的第 $k$ 大。

正确性：对于第 $k$ 大的点对，最坏情况下也会被第 $k$ 次旋转卡壳跑出来，而比他大的所有点对也一定在他之前跑出，所以不会漏决策也不会多不合法的决策。

把所有可能的决策插入一个小根堆中，并保证堆的大小不超过 $k$。可以很轻松的做到 $O(nk(\log n+\log k))$。

其实这个题可以做到 $O(n\log n+nk)$ 的。旋转卡壳部分，可以提前将所有点排好序，然后直接顺序读入还没有被删掉的点。

最后求答案的部分，实际上相当于有一个长度为 $nk$ 的序列，求出序列的前 $k$ 大，怎么做都行，比如分块，设块长为 $B$，每次查询所有块的最大值，删掉一个块的最大值，时间复杂度为 $O(\frac{nk}{B}+B)$，取 $B=\sqrt{nk}$ 这部分即可做到最优理论复杂度为 $O(nk+k\sqrt{nk})$，当然直接取 $B=n$ 也能做到 $O((n+k)k)$。

只需要优化旋转卡壳部分就能跑进最优解第一页了。不知道能不能继续优化。

upd：唐丹了，直接用 nth_element 即可 $O(nk)$，诶话说是不是有个[橙题](https://www.luogu.com.cn/problem/P1138)啊，嘟嘟嘟。DS 真能让人降智啊。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+10;
struct Point{
	ll x,y,id;
	Point(){}
	Point(ll x,ll y,ll id):x(x),y(y),id(id){}
	Point operator + (const Point &u){return Point(x+u.x,y+u.y,0);}
	Point operator - (const Point &u){return Point(x-u.x,y-u.y,0);}
}p[N],a[N],b[N],st[N];
int n,k,m,posa,posb,tp,mk[N],rk[N];
int val[N*105],tot;
ll Cross(Point a,Point b){
	return a.x*b.y-a.y*b.x;
}
void Convex(){
	tp=0;
	for(int i=1;i<=m;i++){
		while(tp>1&&Cross(st[tp]-st[tp-1],a[i]-st[tp])<=0)tp--;
		st[++tp]=a[i];
	}
	for(int i=m-1;i>=1;i--){
		while(tp>1&&Cross(st[tp]-st[tp-1],a[i]-st[tp])<=0)tp--;
		st[++tp]=a[i];
	}
	m=tp-1;
	for(int i=1;i<=m;i++)b[i]=st[i];
	return;
}
ll dist(Point a,Point b){
	return (a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y);
}
ll Area(Point a,Point b,Point c){
	return abs(Cross(a-b,c-b));
}
void calc(){
	m=0;
	for(int i=1;i<=n;i++){
		if(!mk[rk[i]])a[++m]=p[rk[i]];
	}
	if(m==2){
		posa=a[1].id,posb=a[2].id;
		return;
	}
	Convex();
	ll res=0;
	for(int i=1,j=2;i<=m;i++){
		int u=i,v=i%m+1;
		while(Area(b[u],b[v],b[j])<=Area(b[u],b[v],b[j%m+1]))j=j%m+1;
		if(dist(b[u],b[j])>res){
			res=dist(b[u],b[j]);
			posa=b[u].id,posb=b[j].id;
		}
		if(dist(b[v],b[j])>res){
			res=dist(b[v],b[j]);
			posa=b[v].id,posb=b[j].id;
		}
	}
	return;
}
int main(){
	scanf("%d %d",&n,&k);
	for(int i=1;i<=n;i++){
		scanf("%lld %lld",&p[i].x,&p[i].y);
		p[i].id=i,rk[i]=i;
	}
	sort(rk+1,rk+1+n,[&](int u,int v){
		return p[u].x==p[v].x?p[u].y<p[v].y:p[u].x<p[v].x;
	});
	
	for(int _=1;_<=min(k,n/2);_++){
		calc();
		val[++tot]=dist(p[posa],p[posb]);
		mk[posa]=1,mk[posb]=1;
		for(int i=1;i<=n;i++){
			if(!mk[i]){
				val[++tot]=dist(p[posa],p[i]);
				val[++tot]=dist(p[posb],p[i]);
			}
		}
	}
	nth_element(val+1,val+tot-k+1,val+tot+1);
	printf("%lld\n",val[tot-k+1]);
	return 0;
}
```
