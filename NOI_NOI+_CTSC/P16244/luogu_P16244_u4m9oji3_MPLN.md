首先不难发现，可以把问题变成括号深度 $\le i$ 的计数，然后 $ans_i=res-ans_{i-1}$。

考虑一个平面直角坐标系。我们最开始位于 $(0,0)$，然后逐步确定两个括号序列 $A,B$ 的每一项。

若 $A$ 当前这项是左括号，则 $x$ 坐标增加 $1$，反之 $-1$。

若 $B$ 当前这项是左括号，则 $y$ 坐标增加 $1$，反之 $-1$。

则我们共走 $n$ 步，每次 $(x,y)\to (x\pm 1,y\pm 1)$。

加入限制，不能碰到 $x=-1,y=-1$ 和 $x+y=2(i+1)$ 三条直线。

前两条好理解，第三条就是限制重合部分的深度了。

$(x,y)\to (x+1,y+1),(x-1,y-1)$ 这两种情况是重合的，所以需要保证在往右上的过程中不碰到 $x+y=2(i+1)$ 这条斜线；往左下的过程中不碰到 $x+y=-2$ 这条斜线（但这个显然是冗余的）。

所以我们有一个三角形，不能碰到边界，最终走回 $(0,0)$。

我们知道有经典的双线容斥（不知道也没关系），这个其实也十分类似，并没有非常复杂。

依旧这样考虑：碰到了某条线之后，整个坐标系就关于这条线轴对称一下，然后容斥系数乘上 $-1$，开始继续走。

上述操作相当于把另外两条线关于这条线轴对称一下，然后终点也翻过去。如果之后再碰到另两条线就重复这一操作。

因为可以一直翻，所以坐标系上就有很多“终点”，每个终点都挂了一个容斥系数，只需要把 $(0,0)$ 走到每个终点的方案数乘上容斥系数相加即可。

可能有点抽象，具体地有下图（绿点为容斥系数 $1$ 的终点，红点为容斥系数 $-1$ 的终点）：

![](https://cdn.luogu.com.cn/upload/image_hosting/0rdfrtoz.png)

接下来先考虑怎么计算走到终点 $(x,y)$ 的方案数。因为四个斜方向都能走，所以 $x,y$ 坐标其实独立，方案数就是 $\binom{n}{\frac{n+x}{2}}\binom{n}{\frac{n+y}{2}}$。

除以 $2$ 是因为每向一个方向多走一步，另一方向也少走一步，每次贡献都是 $2$。

然后考虑求和，可以按图中四个四个一起求。不难发现右上角是绿的当且仅当 $x,y$ 坐标 $(i+2)$ 的系数都是四的倍数；是红的当且仅当 $x,y$ 坐标 $(i+2)$ 的系数都 $\bmod\,4=2$。因此两种情况各对其中一维坐标求一下组合数的和，平方即可。

有用的坐标有 $O(\frac{n}{i})$ 个，因此所有的 $i$ 做一遍总时间复杂度 $O(n\ln n)$。

代码十分简短。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MOD=998244353;
int fac[1000010],inv[1000010];
inline void upd(int &x,int y){x=(x+y)%MOD;}
inline int qpow(int a,int b){int r=1;while(b){if(b&1) r=r*a%MOD;a=a*a%MOD,b>>=1;}return r;}
inline int C(int a,int b){return (a<b||b<0)?0:fac[a]*inv[b]%MOD*inv[a-b]%MOD;}
int n;
int cal(int x){return C(n,n/2+x/2);}
signed main(){
	fac[0]=1;for(int i=1;i<=1000000;i++)fac[i]=fac[i-1]*i%MOD;
	inv[1000000]=qpow(fac[1000000],MOD-2);
	for(int i=999999;i>=0;i--)inv[i]=inv[i+1]*(i+1)%MOD;
	cin>>n;
	for(int i=1,lst=0;i<=n/2;i++){
		int ev=0,od=0;
		for(int j=-n/i-10;j<=n/i+10;j++) upd(ev,cal(j*4*(i+2))-cal(j*4*(i+2)-2)+MOD);
		for(int j=-n/i-10;j<=n/i+10;j++) upd(od,cal((j*4+2)*(i+2))-cal((j*4+2)*(i+2)-2)+MOD);
		int cur=(ev*ev%MOD-od*od%MOD+MOD)%MOD;
		cout<<(cur-lst+MOD)%MOD<<" ";
		lst=cur; 
	}
	return 0;
}
```

下次不能再不会~~双~~ $x$ 线容斥题了。
