简单的容斥，建议降蓝。（虽然我一开始脑瘫推出了假结论）

# P4515 题解

**题意简述**

给出 $n$ 个等腰直角三角形，求出它们的异或和面积。

**思路引导**

由于 $n\leq 10$，显然可以暴力容斥。

先考虑怎么计算一堆三角形的面积交。我们可以把三角形一个一个地往上去和目前的图形去交。不难发现，交出的结果一定也是一个等腰直角三角形。那么求一堆三角形的面积交就转化成了求若干次两个直角三角形的面积交。

直接用题目的三个参数去计算面积交比较困难，我们可以转换思路。考虑如何表示一个直角三角形。对于三角形 $(X,Y,R)$，我们可以用三条直线（竖边，横边，斜边）来表示：横边 $y=Y$，竖边 $x=X$，斜边 $x+y=X+Y+R$。

显然，两个三角形的交的三条边都来自原来的两个三角形。具体地，新三角形的竖边是原三角形靠右的那一条，横边是原三角形靠上的那一条，斜边是原三角形靠左下的那一条。形式化地，三角形 $(X_0,Y_0,R_0)$ 和 $(X_1,Y_1,R_1)$ 的交的三条边分别是 $x=\max(X_0,X_1)$，$y=\max(Y_0,Y_1)$，$x+y=\min(X_0+Y_0+R_0,X_1+Y_1+R_1)$。那么新三角形的腰长就是 $\min(X_0+Y_0+R_0,X_1+Y_1+R_1)-\max(X_0,X_1)-\max(Y_0,Y_1)$。

设 $A_S$ 表示集合 $S$ 内三角形的面积交。那么答案就是：
$$
\sum_{S}(-2)^{|S|-1}\cdot A_S
$$

这个容斥系数算是一个结论吧？证明略去。

**代码**

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
int n,x[11],y[11],r[11];
int main(){
	cin>>n;
	for(int i=1;i<=n;++i)
		scanf("%d%d%d",x+i,y+i,r+i);
	double ans=0; 
	for(int s=1;s<(1<<n);++s){
		int cnt=0,curx=0,cury=0,curl=1e9;
		for(int i=1;i<=n;++i){
			if(s&(1<<(i-1))){
				cnt++;
				curx=max(curx,x[i]);
				cury=max(cury,y[i]);
				curl=min(curl,x[i]+y[i]+r[i]);
			}
		}
		int rr=max(curl-curx-cury,0);
		LL area=1ll*rr*rr;
		ans+=area*(1ll<<(cnt-1))*((cnt&1)?1:-1);
	}
	ans/=2;
	printf("%.1lf",ans);
	return 0;
}
```
