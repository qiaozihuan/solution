题意：求 $\min\limits_{(x+a)\mid(y+b)} |a|+|b|$。

先来一个 $O(T\sqrt V)$ 的做法。

设 $x_0=x+a,y_0=y+b$。有 $y_0=kx_0$。（$x\le y$）

发现当 $k$ 已知时，$ans=\min(y\bmod k+|\lfloor \frac{y}{k}\rfloor-x|,y\bmod k+k-y+|\lfloor \frac{y}{k}\rfloor-x+1|)$；当 $x_0$ 已知时，同理，可以 $O(1)$ 算出答案。根号分治一下，分开枚举 $k$ 和 $x_0$。

我们加一个最优性剪枝，直接过了。

复杂度证明可以参考官解。

```
#include<bits/stdc++.h>
#define ll long long
#define A abs
using namespace std;
ll T,x,y,ans;
ll Y(ll z){return min(x-x/z*z,((x-1)/z+1)*z-x)+A(y-z);}
ll K(ll k){return min(x-x/k*k+A(x/k-y),x/k*k+k-x+A(x/k+1-y));}
ll C(){
	if(y<=x/y){ 
		ans=Y(y);
		for(int i=1;i<ans;i++)  ans=min({ans,Y(y+i),Y(y-i)});
	}else{
		ans=K(x/y);
		for(int i=x/y;y-x/i<ans;i++) ans=min(ans,K(i));
		for(int i=x/y;x/i-y<ans;i--) ans=min(ans,K(i));
	}
	return ans;
}
int main(){
	cin>>T;
	while(T--) cin>>x>>y,x<y?swap(x,y),0:0,cout<<C()<<'\n';
	return 0;
}
```
