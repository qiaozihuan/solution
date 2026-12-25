## 思路：

1. 我们先将表示围栏的式子转换一下，得：$y=-\frac{a}{b}x+\frac{c}{b}$。
2. 对于点 $j$ 和围栏 $i$，如果 $y_{j}-\frac{a_{i}}{b_{i}}x_{j}+\frac{c_{i}}{b_{i}}\le 0$，则点 $j$ 在围栏 $i$ 一侧；如果 $y_{j}-\frac{a_{i}}{b_{i}}x_{j}+\frac{c_{i}}{b_{i}}\ge 0$，则点 $j$ 在围栏 $i$ 一侧；因此如果围栏 $i$ 之前的点都**只**满足以上的一项这个栅栏就是有用的。
3. 所以我们设 $fmx_{i}$ 为围栏 $i$ 之前的点 $j$ 所能求出的 $y_{j}-\frac{a_{i}}{b_{i}}x_{j}+\frac{c_{i}}{b_{i}}$ 的最大值，$fmn_{i}$ 为围栏 $i$ 之前的点 $j$ 所能求出的 $y_{j}-\frac{a_{i}}{b_{i}}x_{j}+\frac{c_{i}}{b_{i}}$ 的最小值。如果 $fmx_{i}$ 为正，$fmn_{i}$ 为负，则围栏 $i$ 是无用的。
4. 为了求出 $fmx_{i}$ 和 $fmn_{i}$，我们把式子再转化一下（以 $fmn_{i}$ 为例，$fmx_{i}$ 类似），得 $y_{j}= fmn_{i}-\frac{c_{i}}{b_{i}}+\frac{a_{i}}{b_{i}}\times x_{j}$。设 $fmn_{i}-\frac{c_{i}}{b_{i}}$ 为 $b$，$y_{j}$ 为 $y$，$\frac{a_{i}}{b_{i}}\times x_{j}$ 为 $x$。式子变成 $y= kx+b$，为了使 $fmn$ 最小，我们要使 $b$，即截距最小。
5. 因为斜率（即 $k$）不单调，可以用 CDQ 分治进行计算，具体做法可以看[货币兑换](https://www.luogu.com.cn/problem/P4027)，因为剩余做法与此题相似，这里就不描述了。

---

## 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define N 500005
int n,m,top;
struct P{int a,b,c,x,y,fmn,fmx;int op,t;}p[N],z[N];
bool cmpr(P a,P b){return a.x==b.x?a.y<b.y:a.x<b.x;}//注意！排序要排彻底！
bool cmprr(P a,P b){return a.x==b.x?a.y>b.y:a.x<b.x;}//注意！排序要排彻底！
bool cmpt(P a,P b){return a.t<b.t;}
void cdq(int l,int r){
	if(l==r){return ;}
	int mid=(l+r)>>1;
	cdq(l,mid);
	for(int i=l;i<=mid;i++) p[i].x=p[i].a,p[i].y=-p[i].b; 
	sort(p+l,p+mid+1,cmpr),top=0;
	for(int i=l;i<=mid;i++){
		if(p[i].op==2) continue;
		while(top>1&&(p[i].y-z[top].y)*(z[top].x-z[top-1].x)<=(z[top].y-z[top-1].y)*(p[i].x-z[top].x)) --top;
		z[++top]=p[i];
	}
	for(int i=mid+1;i<=r;i++){
		if(p[i].op==1) continue;
		int ls=1,rs=top;
		while(ls<=rs){
			int midd=(ls+rs)>>1;
			if(midd==1||p[i].a*(z[midd].x-z[midd-1].x)>=(z[midd].y-z[midd-1].y)*p[i].b) ls=midd+1,p[i].fmn|=(-p[i].a*z[midd].a+p[i].c-z[midd].b*p[i].b)<=0;
			else rs=midd-1;
		}
	}
	for(int i=l;i<=mid;i++) p[i].x=-p[i].a,p[i].y=-p[i].b; 
	sort(p+l,p+mid+1,cmprr),top=0;
	for(int i=l;i<=mid;i++){
		if(p[i].op==2) continue;
		while(top>1&&(p[i].y-z[top].y)*(z[top].x-z[top-1].x)>=(z[top].y-z[top-1].y)*(p[i].x-z[top].x)) --top;
		z[++top]=p[i];
	}
	for(int i=mid+1;i<=r;i++){
		if(p[i].op==1) continue;
		int ls=1,rs=top;
		while(ls<=rs){
			int midd=(ls+rs)>>1;
			if(midd==1||-p[i].a*(z[midd].x-z[midd-1].x)<=(z[midd].y-z[midd-1].y)*p[i].b) ls=midd+1,p[i].fmx|=(-p[i].a*z[midd].a+p[i].c-z[midd].b*p[i].b)>=0;
			else rs=midd-1;
		}
	}
	cdq(mid+1,r);
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>p[i].a>>p[i].b,p[i].op=1;
	for(int i=1;i<=m;i++){
		cin>>p[i+n].op>>p[i+n].a>>p[i+n].b,p[i+n].t=i;
		if(p[i+n].op==2)cin>>p[i+n].c;
		if(p[i+n].op==2&&p[i+n].b<0) p[i+n].a*=-1,p[i+n].b*=-1,p[i+n].c*=-1;//使b不为负
	}
	cdq(1,n+m);
	sort(p+1,p+n+m+1,cmpt);
	for(int i=1;i<=m+n;i++){
		if(p[i].op==2){
			if(p[i].fmn&&p[i].fmx) cout<<"NO\n";
			else cout<<"YES\n";
		}
	}
	return 0;
}
```
