# Solution

卡精度差评。

对于一个篮球 $(l,r,v,a)$，他在 $t$ 时刻的高度为：

$$
\begin{aligned}
& -\dfrac{1}{2}g(t-l)^2 + v(t-l)+a \\
=& \color{red}{-\dfrac{1}{2}gt^2} + \color{blue}{(v + gl)t}+\color{orange}{a-vl-\dfrac{1}{2}gl^2}
\end{aligned}
$$

红色只和 $t$ 有关，蓝色和黄色看成一个一次函数 $f(x)=(v+gl)x + a-vl-\dfrac{1}{2}gl^2$。

使用动态开点李超树维护即可。

我想把 $1000t$ 当做坐标，这样就全是整数非常容易处理。

但是貌似会有误差。得手动修正。

```cpp
#include<bits/stdc++.h>
#define ld long double
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10,C=100+5;
const ld INF=1e18;
int m,rt,vis[MAXN*C],tot;
struct Segment {ld k,b;ld f(ld x) {return k*(1.0*x/1000)+b;}};
struct Node {int lson,rson;Segment s;}t[MAXN*C];
#define mid (l+(r-l)/2)
void update(int& u,int l,int r,int x,int y,Segment s) {
	if(!u) u=++tot;
	if(x<=l&&r<=y) {
		if(vis[u]==0) return vis[u]=1,t[u].s=s,void();
		if(t[u].s.f(mid)<s.f(mid)) swap(s,t[u].s);
		if(l!=r) {
			if(t[u].s.k<=s.k) update(t[u].rson,mid+1,r,x,y,s);
			else update(t[u].lson,l,mid,x,y,s);	
		}
		return ;
	}
	if(x<=mid) update(t[u].lson,l,mid,x,y,s);
	if(y>mid) update(t[u].rson,mid+1,r,x,y,s);
	return ;
}
ld query(int u,int l,int r,int x) {
	if(!u) return -INF;
	ld ans=-INF;
	if(vis[u]) ans=t[u].s.f(x);
	if(x<=mid) ans=max(ans,query(t[u].lson,l,mid,x));
	else ans=max(ans,query(t[u].rson,mid+1,r,x));
	return ans;
}
int trans(long double x) {
	x*=1000;
	int v=floor(x),vv=ceil(x);
	if(x-v<vv-x) return v;
	return vv;	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>m;
	ffor(i,1,m) {
		string S;
		cin>>S;
		if(S=="query") {
			ld x;
			cin>>x;
			ld ans=query(rt,-1000000000,1000000000,trans(x));
			if(ans<=-INF+1e-10) cout<<"Undefined\n";
			else cout<<fixed<<setprecision(10)<<ans-4.9*x*x<<'\n';
		}
		else {
			ld l,r,v,a;
			cin>>a>>v>>l>>r;
			update(rt,-1000000000,1000000000,trans(l),trans(r),{v+9.8*l,-4.9*l*l-v*l+a});
		}
	}
	return 0;
}
/*
-1/2g(x-l)^2+v(x-l)+a
-0.5g(x^2-2lx+l^2)+vx-vl+a
-4.9(x^2-2lx+l^2)+vx-vl+a
-4.9x^2+(v+9.8l)x-4.9l^2-vl+a
*/
```
