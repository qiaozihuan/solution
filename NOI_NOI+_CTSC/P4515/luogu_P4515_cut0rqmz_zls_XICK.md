## Preface

这是一个 $O(n^3)$ 的解法，应该是目前可见的最优复杂度，自认为是最好理解的 Sol。

题解区仅有 [@ix35]() 大佬提到了 $O(n^3)$ 的解法，但是仍然有容斥的推导，这对于笔者这样的数学蒟蒻来讲无疑是不友好的。

由于某计划将该题列入差分题单中，这里提出一个很轻易的三维差分解法（下文下标均为 1-based）。

## Sol

一个三角形 $\{x_i,y_i,r_i\}$ 我们可以用三个不等式来表述：

$$
\begin{cases}
x \geq x_i \\
y \geq y_i \\
x+y \le x_i+y_i+r_i
\end{cases}
$$

画个图应该很好理解，$x=x_i$、$y=y_i$、$x+y=x_i+y_i+r_i$ 三条线围成的范围就是这个三角形，我们考虑以它们为三个维度进行计算。

首先需要离散化，这样三维都是 $O(n)$ 的，记 $z_i=x_i+y_i+r_i$，上界为 $M$，于是一个三角形就对应这样的长方体：

$$\left[x_i,M\right] \times [y_i,M] \times [1,z_i]$$

对 $8$ 个角进行**异或差分**，然后前缀和即可，这样就得到了每个小长方体对应的小三角形覆盖的奇偶性。

最后考虑一下面积计算，假如我们有矩形 $$\left[a,c\right] \times \left[b,d\right]$$，它受到了一个 $x+y \le l$ 的限制，此时 $x+y = l$ 这条直线会与这个矩形某些边相交，我们考虑对这条线翻折，合法面积变为 $2$ 倍：



::::info[图片 1]
![](https://cdn.luogu.com.cn/upload/image_hosting/ko1euwi9.webp)
::::



这时所有面积都可以用**正方形**表示，图中合法面积 $S=(l-a-b)^2-(l-b-c)^2-(l-a-d)^2$，但是矩形拉长或直线左移时 $x+y=l$ 与矩形的交点不同，左上、右下两块不合法矩形不一定存在，我们将其一般化：

$$
G(x)=
\begin{cases}
x^2& x \geq 0 \\
0& else
\end{cases}
$$

于是 $S=G(l-a-b)-G(l-b-c)-G(l-a-d)$，特别地，当直线与矩形无交点时：



::::info[图片 2]
![](https://cdn.luogu.com.cn/upload/image_hosting/sn3l9u9e.webp)
::::


这里中间的正方形面积减去了两次，所以结合这种情况我们得到最一般的式子：

$$S(l)=G(l-a-b)+G(l-c-d)-G(l-a-d)-G(l-b-c)$$

记三维中每个小长方体 $x+y$ 这一维为 $z_k$、$z_{k+1}$，那么总对应面积：

$$Ans= \sum_{i=1}^{M-1}\sum_{j=1}^{M-1}\sum_{k=1}^{M-1}(S(z_{k+1})-S(z_k))$$

其中 $S$ 式对应的 $a$、$b$、$c$、$d$ 为 $x_i$、$y_j$、$x_{i+1}$、$y_{j+1}$。

然后不要忘记上面我们面积统计的是 $2$ 倍，最后除回来就行。



::::success[AC code]
```cpp
#include <bits/stdc++.h>
#define zls rp++
#define ll long long
#define pii pair<ll,int>
using namespace std;
const int inf=2e9;
const ll md=998244353;
const double eps=1e-7;
int n,m,x[105],y[105],z[105],r[105],nx,ny,nz;
ll lx[105],ly[105],lz[105],ans=0;
ll G(ll x){return (x<0?0:x*x);}
ll Sq(ll a,ll b,ll c,ll d,ll l){
	return G(l-a-b)+G(l-c-d)-G(l-b-c)-G(l-a-d);
}
int s[105][105][305];
void work(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>x[i]>>y[i]>>r[i];
		z[i]=x[i]+y[i]+r[i];
		m=max(m,z[i]);
		lx[i]=x[i];ly[i]=y[i];lz[i]=z[i];
	}
	lx[n+1]=ly[n+1]=lz[n+1]=m;
	lx[n+2]=ly[n+2]=lz[n+2]=0;
	sort(lx+1,lx+3+n);sort(ly+1,ly+3+n);sort(lz+1,lz+3+n);
	for(int i=1;i<=n+2;i++){
		if(lx[i]!=lx[i-1])lx[++nx]=lx[i];
		if(ly[i]!=ly[i-1])ly[++ny]=ly[i];
		if(lz[i]!=lz[i-1])lz[++nz]=lz[i]; 
	}
	for(int i=1;i<=n;i++){
		x[i]=lower_bound(lx+1,lx+1+nx,x[i])-lx;
		y[i]=lower_bound(ly+1,ly+1+ny,y[i])-ly;
		z[i]=lower_bound(lz+1,lz+1+nz,z[i])-lz;
		s[x[i]][y[i]][1]^=1;
		s[x[i]][y[i]][z[i]]^=1;
		s[x[i]][ny][1]^=1;
		s[x[i]][ny][z[i]]^=1;
		s[nx][y[i]][1]^=1;
		s[nx][y[i]][z[i]]^=1;
		s[nx][ny][1]^=1;
		s[nx][ny][z[i]]^=1;
	}
	for(int i=1;i<=nx;i++)
		for(int j=1;j<=ny;j++)
			for(int k=1;k<=nz;k++)
				s[i][j][k]^=s[i-1][j][k];
	for(int j=1;j<=ny;j++)
		for(int i=1;i<=nx;i++)
			for(int k=1;k<=nz;k++)
				s[i][j][k]^=s[i][j-1][k];
	for(int k=1;k<=nz;k++)
		for(int i=1;i<=nx;i++)
			for(int j=1;j<=ny;j++)
				s[i][j][k]^=s[i][j][k-1];
	for(int i=1;i<nx;i++)
		for(int j=1;j<ny;j++)
			for(int k=1;k<nz;k++)
				if(s[i][j][k])
					ans+=Sq(lx[i],ly[j],lx[i+1],ly[j+1],lz[k+1])
						-Sq(lx[i],ly[j],lx[i+1],ly[j+1],lz[k]);
	cout<<fixed<<setprecision(1)<<ans*1.0/2;
}
int main(){
	//freopen("ansin.in","r",stdin);
	//freopen("ansout.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	work();
	return 0;
}
```
::::

## Afterword

笔者这种数学笨蛋就会这种了。

把异或差分改成普通差分这就是一个三角形面积并的 Sol 了。

$n$ 完全可以加到 $300$，~~狠狠杀掉容斥的异端做法。~~
