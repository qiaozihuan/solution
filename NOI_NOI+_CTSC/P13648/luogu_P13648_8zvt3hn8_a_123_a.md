题意简化：给定 $n$ 个点和连边方式，有向图，问最大独立集大小。

因为建出图后我们可以发现这是一个传递闭包。所以求最大独立集我们只需要求最小链覆盖即可，对于这个我们一般使用二分图匹配。

#### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 505
#define intl long long
#define For(i,a,b) for(intl i=a;i<=b;i++)
#define deo(i,a,b) for(intl i=a;i>=b;i--)
intl read() {
	intl x=0,k=1;char ch=getchar();
	while(!isdigit(ch)) {if(ch == '-') k=-1;ch=getchar();}
	while(isdigit(ch)) {x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return x*k;
}
struct Point {
	intl x,y,s;
}a[N];
intl dis[N][N], n, ans, vis[N], cp[N];
intl get(intl u) {
	For(v,1,n) if(dis[u][v]) {
		if(!vis[v]) {
			vis[v] = 1;
			if(!cp[v] || get(cp[v])) return cp[v] = u, 1;
		}
	}
	return 0;
}
int main() {
	n = read();
	For(i,1,n) {
		a[i].x = read(), a[i].y = read(),a[i].s = read();
	}
	For(i,1,n) For(j,1,n) if(max(abs(a[i].x-a[j].x),abs(a[i].y-a[j].y)) <= max(a[i].s, a[j].s) && a[i].y < a[j].y) dis[i][j] = 1;
	For(k,1,n) For(i,1,n) For(j,1,n) dis[i][j] |= (dis[i][k]&dis[k][j]);
	For(i,1,n) {
		For(j,1,n) vis[j] = 0;
		ans += get(i);
	}
	printf("%lld\n", (ans?n-ans+1:-1));
	return 0;
}


```
