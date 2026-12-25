# NOIP2023 T3

## 题意（核心，修改什么不说了）

给定序列 $x(len=n),y(len=m)$，称 $f$ 的扩展序列 $g$：$\exists c$，将 $f_i$ 写 $c_i>1$ 次构成 $g$。问是否存在长度为 $10^{100}$ 的两个序列 $a,b$ 分别为 $x,y$ 的扩展且 $\forall(a_i-b_i)(a_j-b_j)>0$。

## 做法

由于 $x,y$ 对称，不妨令 $x_1>y_1$。

观察得出一个 $x$ 元素（在 $a$ 中）匹配多个 $y$ 元素或一个 $y$ 元素匹配多个 $x$ 元素，不存在一个 $x$ 元素与 $y$ 元素相交一半。即任意两个元素要么不相交，要么包含。

考虑画一个 $n\times m$ 的网格图，如果 $x_i>y_j$，那么在 $(i,j)$ 处打勾，否则打叉。然后要找一条“打勾路径”，每一步往右/下/右下走。往右表示 $x_i$ 匹配多个，往下表示 $y_i$ 匹配多个，右下表示匹配结束。（观察：不可能往右紧跟往下，因为可以被右下代替，实际意义为两元素重合且不包含）

于是可以 $\Theta(nm)$ DP 啦！由于实际题目中有修改，还要乘 $q$。（35pts）

为方便理解，给出样例最初的图解（绿表示勾，红表示叉，灰表示路径）：

![样例解释1.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_fd06ec798d-样例解释1.png) 

然后再看特殊性质 1（这里交换一下 $x,y$，即 $x_1>y_1$，方便后序说明），发现如果可以必然最后一行、一列都是勾，即：

![特殊性质.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_067cce758d-特殊性质.png) 

如果除去最后一行的最大值 $a$ 和所有列的最大值 $b$，$a$ 更大，则问题规模缩小到蓝框区域：

![特殊性质1.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_0fcb61858d-特殊性质1.png) 

否则：

![特殊性质4.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_18ee38b18d-特殊性质4.png) 

如果除去最后列的最小值 $c$ 和所有行的最小值 $d$，$c$ 更小，则问题规模缩小至蓝框：

![特殊性质2.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_1fcb0ddf8d-特殊性质2.png) 

否则：

![特殊性质3.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_287cdcaa8d-特殊性质3.png) 

如果 $b$ 更大，$d$ 更小，就走不出去了：

![不可以.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_2fd782308d-不可以.png) 

回归无特殊性质，发现所有行的最大值必须最大，所有列的最小值必须最小，否则就会有一列或一行全是红的走不出去了（这里不放图了），否则图长这样，对两个蓝框分别处理，后缀处理方法类似：

![一般.png](https://cdn.acwing.com/media/article/image/2023/11/28/60248_38844a5a8d-一般.png)

边界状态：只有一行**或**一列，因为这时候全是绿的（因为在问题规模变小的时候也保持最后一行、一列都是绿的）

时间复杂度 $q(n+m)$，因为问题规模最多缩小 $\Theta(n+m)​$ 次。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 5e5 + 10;

int n, m;

int x[N], y[N];

namespace chk
{

int mxxp[N], mnxp[N], mxxs[N], mnxs[N];
int mxyp[N], mnyp[N], mxys[N], mnys[N];

bool pre(int X, int Y, int *x, int *y, int n, int m)
{
	if(X<=1||Y<=1) return 1;
	if(x[mxxp[X-1]]>y[mxyp[Y]]) return pre(mxxp[X-1],Y,x,y,n,m);
	if(y[mnyp[Y-1]]<x[mnxp[X]]) return pre(X,mnyp[Y-1],x,y,n,m);
	return 0;
}

bool suf(int X, int Y, int *x, int *y, int n, int m)
{
	if(X>=n||Y>=m) return 1;
	if(x[mxxs[X+1]]>y[mxys[Y]]) return suf(mxxs[X+1],Y,x,y,n,m);
	if(y[mnys[Y+1]]<x[mnxs[X]]) return suf(X,mnys[Y+1],x,y,n,m);
	return 0;
}

bool main(int *x, int *y, int n, int m)
{
	if(x[1]<=y[1]||x[n]<=y[m]) return 0;
	int i;
	for(i=1;i<=n;i++)if(i==1||x[i]>x[mxxp[i-1]])mxxp[i]=i;else mxxp[i]=mxxp[i-1];
	for(i=1;i<=n;i++)if(i==1||x[i]<x[mnxp[i-1]])mnxp[i]=i;else mnxp[i]=mnxp[i-1];
	for(i=n;i>=1;i--)if(i==n||x[i]>x[mxxs[i+1]])mxxs[i]=i;else mxxs[i]=mxxs[i+1];
	for(i=n;i>=1;i--)if(i==n||x[i]<x[mnxs[i+1]])mnxs[i]=i;else mnxs[i]=mnxs[i+1];
	for(i=1;i<=m;i++)if(i==1||y[i]>y[mxyp[i-1]])mxyp[i]=i;else mxyp[i]=mxyp[i-1];
	for(i=1;i<=m;i++)if(i==1||y[i]<y[mnyp[i-1]])mnyp[i]=i;else mnyp[i]=mnyp[i-1];
	for(i=m;i>=1;i--)if(i==m||y[i]>y[mxys[i+1]])mxys[i]=i;else mxys[i]=mxys[i+1];
	for(i=m;i>=1;i--)if(i==m||y[i]<y[mnys[i+1]])mnys[i]=i;else mnys[i]=mnys[i+1];
	if(x[mnxp[n]]<=y[mnyp[m]]||x[mxxp[n]]<=y[mxyp[m]]) return 0;
	int midx = mxxp[n], midy = mnyp[m];
	return pre(midx,midy,x,y,n,m) && suf(midx,midy,x,y,n,m);
}

}//namespace chk

pair<int*,int> stk[N];int top;

void store(int &x)
{
	stk[++top] = make_pair(&x,x);
} 

void restore()
{
	while(top)
	{
		*stk[top].first = stk[top].second;
		top--;
	}
}

int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0); 
	int c, q, i;
	cin>>c>>n>>m>>q;
	for(i=1;i<=n;i++) cin>>x[i];
	for(i=1;i<=m;i++) cin>>y[i]; 
	if(x[1]>y[1]) cout<<chk::main(x,y,n,m);
	else cout<<chk::main(y,x,m,n);
	while(q--)
	{
		int kx, ky;
		cin>>kx>>ky;
		while(kx--)
		{
			int a, b;
			cin>>a>>b;
			store(x[a]);
			x[a] = b;
		}
		while(ky--)
		{
			int a, b;
			cin>>a>>b;
			store(y[a]);
			y[a] = b;
		}
		if(x[1]>y[1]) cout<<chk::main(x,y,n,m);
		else cout<<chk::main(y,x,m,n);
		restore();
	}
	return 0;
}
```
