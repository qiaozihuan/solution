题目中的距离为曼哈顿距离，记为 $\operatorname{dis}(i,j)=|x_i-x_j|+|y_i-y_j|$。

枚举一个点 $i$，现在问题是对于一个 $i$ 怎么快速找出 $\max_{j=1}^n \operatorname{dis}(i,j)$ 与 $\min_{j=1}^n \operatorname{dis}(i,j)$。

分类讨论拆掉绝对值：

$$
\operatorname{dis}(i,j)=
\left\{\begin{matrix}
x_j+y_j-x_i-y_i&x_i\le x_j\wedge y_i\le y_j\\
x_j-y_j-x_i+y_i&x_i\le x_j\wedge y_i>y_j\\
-x_j+y_j+x_i-y_i&x_i>x_j\wedge y_i\le y_j\\
-x_j-y_j+x_i+y_i&x_i>x_j\wedge y_i>y_j\\
\end{matrix}\right.
$$

发现后面的限制放在平面相中当于点 $(x_i,y_i)$ 的右上、右下、左上、左下方。

直接维护最值是二维问题，不好做。

可以将一维排序，然后按顺序加入点。

例如按 $y$ 排序并从大到小加入点，这样在处理 $i$ 时已经加入过的点 $j$ 满足 $y_i>y_j$。

对于 $y_i<y_j$ 的限制可以倒过来做一遍。这样就少了一维。

将另一维离散化，发现每次查询的是前/后缀，可以使用树状数组维护。

```cpp
#include<bits/stdc++.h>
#define N 100005
#define inf ll(UINT_MAX)
using namespace std;
using ll=long long;
struct Point{
	ll x,y;
	bool operator<(const Point t)
		const{return y<t.y;}
}a[N];
int n,m,b[N];
ll ma[N],mi[N],ans=inf;
class Fenwick{
	#define lb(i) ((i)&-(i))
	private:
		ll mi[N],ma[N];
	public:
        void reset(){
            for(int i=1;i<=m;i++)
                ma[i]=-inf,mi[i]=inf;
        }
        void upd(int p,ll v){
            for(;p<=m;p+=lb(p))
				ma[p]=max(ma[p],v),
				mi[p]=min(mi[p],v);
        }
		Point query(int x){
            ll maxx=-inf,minx=inf;
            for(;x;x-=lb(x)) maxx=max(maxx,ma[x]),minx=min(minx,mi[x]);
            return {maxx,minx};
        }
}tr1,tr2;
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		scanf("%lld%lld",&a[i].x,&a[i].y),
		b[++m]=a[i].x,ma[i]=-inf,mi[i]=inf;
	sort(a+1,a+n+1),sort(b+1,b+m+1);
	m=unique(b+1,b+m+1)-b-1,tr1.reset(),tr2.reset();
	for(int i=1;i<=n;i++){
		int x=lower_bound(b+1,b+m+1,a[i].x)-b;
		Point t1=tr1.query(m-x+1);
		Point t2=tr2.query(x);
		ma[i]=max(ma[i],t1.x-a[i].x+a[i].y);
		ma[i]=max(ma[i],t2.x+a[i].x+a[i].y);
		mi[i]=min(mi[i],t1.y-a[i].x+a[i].y);
		mi[i]=min(mi[i],t2.y+a[i].x+a[i].y);
		tr1.upd(m-x+1,a[i].x-a[i].y);
		tr2.upd(x,-a[i].x-a[i].y);
	}tr1.reset(),tr2.reset();
	for(int i=n;i;i--){
		int x=lower_bound(b+1,b+m+1,a[i].x)-b;
		Point t1=tr1.query(m-x+1);
		Point t2=tr2.query(x);
		ma[i]=max(ma[i],t1.x-a[i].x-a[i].y);
		ma[i]=max(ma[i],t2.x+a[i].x-a[i].y);
		mi[i]=min(mi[i],t1.y-a[i].x-a[i].y);
		mi[i]=min(mi[i],t2.y+a[i].x-a[i].y);
		tr1.upd(m-x+1,a[i].x+a[i].y);
		tr2.upd(x,-a[i].x+a[i].y);
        ans=min(ans,ma[i]-mi[i]);
	}printf("%lld",ans);
	return 0;
}
```
