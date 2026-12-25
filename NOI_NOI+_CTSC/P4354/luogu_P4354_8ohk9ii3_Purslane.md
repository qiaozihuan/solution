## Solution

题解还是太聪明了，其实可以简单分讨一下。

注意到圆的半径很小，方格也很小，所以应该是依赖值域计算。

如果线段是横线或者竖线，都可以直接快速 $O(x)$ 计算。

如果斜线，不妨设这条线的斜率的绝对值 $\le 1$，否则可以通过旋转 $90^{\circ}$ 实现。

![](https://s21.ax1x.com/2024/08/06/pkxt4Mt.png)

我们发现，在线段每个 $x \in \mathbb N$ 对应的位置，假设对应纵坐标为 $y$，那么 只有 $\lfloor y \rfloor$、$\lfloor y \rfloor - 1$、$\lceil y \rceil$、$\lceil y \rceil + 1$  四个位置为圆心的圆有可能和这条线段相交。暴力判断即可。

复杂度 $O(nk)$，$k$ 为方格大小。

```cpp
#include<bits/stdc++.h>
#define ld long double
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,MAXM=500+10;
int n,m,id[MAXM][MAXM];
ld r[MAXN];
int check(int x,int y,int xx,int yy,int rx,int ry,ld r) {
	int S=abs((rx-x)*(yy-y)-(ry-y)*(xx-x));
	ld d=1.0*S/sqrt(1.0*(xx-x)*(xx-x)+1.0*(yy-y)*(yy-y));
	if(d>r+1e-10) return 0;
	if((x-xx)*(x-xx)+(y-yy)*(y-yy)+(rx-x)*(rx-x)+(ry-y)*(ry-y)<(rx-xx)*(rx-xx)+(ry-yy)*(ry-yy)||(x-xx)*(x-xx)+(y-yy)*(y-yy)+(rx-xx)*(rx-xx)+(ry-yy)*(ry-yy)<(rx-x)*(rx-x)+(ry-y)*(ry-y)) {
		return r*r>(rx-x)*(rx-x)+(ry-y)*(ry-y)||r*r>(rx-xx)*(rx-xx)+(ry-yy)*(ry-yy);
	}
	return 1;
}
int solve(int rx,int ry,int x,int y,int xx,int yy) {
	if(rx<1||ry<1||rx>500|ry>500) return 0;
	if(id[rx][ry]) return check(x,y,xx,yy,rx,ry,r[id[rx][ry]]);
	return 0;	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {int x,y;cin>>x>>y>>r[i],id[x][y]=i;}
	cin>>m;
	ffor(i,1,m) {
		int x,y,xx,yy;
		cin>>x>>y>>xx>>yy;
		if(abs(x-xx)>=abs(y-yy)) {
			if(x>xx) swap(x,xx),swap(y,yy);
			int ans=0;
			ffor(j,x,xx) {
				ld Y=y+1.0*(yy-y)/(xx-x)*(j-x);
				ans+=solve(j,floor(Y),x,y,xx,yy);
				ans+=solve(j,floor(Y)-1,x,y,xx,yy);
				ans+=solve(j,floor(Y)+1,x,y,xx,yy);
				ans+=solve(j,floor(Y)+2,x,y,xx,yy);	
			}
			cout<<ans<<'\n';
		}
		else {
			if(y>yy) swap(x,xx),swap(y,yy);
			int ans=0;
			ffor(j,y,yy) {
				ld X=x+1.0*(xx-x)/(yy-y)*(j-y);
				ans+=solve(floor(X),j,x,y,xx,yy);
				ans+=solve(floor(X)-1,j,x,y,xx,yy);
				ans+=solve(floor(X)+1,j,x,y,xx,yy);
				ans+=solve(floor(X)+2,j,x,y,xx,yy);	
			}
			cout<<ans<<'\n';	
		}
	}
	return 0;
}
```
