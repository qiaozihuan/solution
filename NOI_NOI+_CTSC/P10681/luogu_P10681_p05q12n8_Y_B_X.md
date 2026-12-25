[原题链接](https://www.luogu.com.cn/problem/P10681)

>题意：
求每行每列的和只能是 $1$ 或者 $2$ 的 $n\times m$ 的 $01$ 矩阵个数\
$n,m\leq 3000$

给一个好想的纯生成函数做法。

首先有一个 $O(n^3)$ 的 $dp$：设 $f_{i,c_0,c_1}$ 表示当前填了前 $i$ 列，共有 $c_0$ 行的和是 $0$，$c_1$ 行的和是 $1$。枚举再填一列对每行和的转移情况（两个 1 变 2，0 变 1 和 1 变 2 各一个，两个 0 变 1，一个 1 变 2，一个 0 变 1），那么有：

$$f_{i,c_0,c_1}=f_{i-1,c_0,c_1+2}\binom{c_1+2}{2}+f_{i-1,c_0+1,c_1}(c_0+1)c_1+f_{i-1,c_0+2,c_1-2}\binom{c_0+2}{2}+f_{i-1,c_0,c_1+1}(c_1+1)+f_{i-1,c_0+1,c_1-1}(c_0+1)$$

大力生成，设 $\displaystyle F_i(x,y)=\sum_{c_0\geq 0,c_1\geq 0}f_{i,c_0,c_1}x^{c_0}y^{c_1}$，记算子 $D_{x},D_{y}$ 分别代表对 $x,y$ 求偏导，则有：

$$F_{i}(x,y)=\left(\frac{1}{2}{D_{y}}^2+yD_{x}D_{y}+\frac{1}{2}y^2{D_{x}}^2+yD_{x}+D_{y}\right)F_{i-1}(x,y),F_{0}(x,y)=x^n$$

这当然是很丑的，于是会想去配方，注意 $D_{y}\left(yD_{x}\right)=yD_{x}D_{y}+D_{x}$，于是有（算子上的指数指依次复合）：

$$F_{m}(x,y)=\left\{\frac{\left(yD_{x}+D_{y}+2\right)\left(yD_{x}+D_{y}\right)-D_{x}}{2}\right\}^{(m)}x^n$$

很自然地想到把那个 $-D_{x}$ 拎出来弄（与 $x$ 相关的算子仅有 $D_x$，拎出来是合法的），枚举选了 $k$ 个 $-D_x$，得到：

$$F_{m}(x,y)\times 2^m=\sum_{k=0}^{m}\binom{m}{k}(-1)^k n^{\underline k}\left\{(yD_{x}+D_{y}+2)(yD_{x}+D_{y})\right\}^{(m-k)}x^{n-k}$$

注意我们要求的是 $\sum\limits_{c_1=0}^{n}f_{m,0,c_1}$，即 $F_{m}(0,1)$，那只用考虑 $H_{n,m}=\left\{(yD_{x}+D_{y}+2)(yD_{x}+D_{y})\right\}^{(m)}x^{n}\mathrm{|}_{x=0,y=1}$

同样的，看那个 $+2$ 也不爽，照样拎出来做掉：$\displaystyle H_{n,m}=\sum_{t=0}^{m}\binom{m}{t}2^t g_{n,2m-t}$，其中 $g_{n,m}=\left(yD_x+D_y\right)^{(m)}x^n\mathrm{|}_{x=0,y=1}$，现在只用搞出 $g$ 就行了。

手玩一下 $m\leq 5$，可以发现一般规律：

$$\left(yD_x+D_y\right)^{(m)}x^n=\sum_{i=0}^{\lfloor\frac{m}{2}\rfloor}n^{\underline{m-i}}x^{n-m+i}y^{m-2i}\left|\begin{matrix}m\\i\end{matrix}\right|$$

对右边再算个 $yDx+Dy$，可以归纳证明该形式成立，同时得到递推式：

$$\left|\begin{matrix}m+1\\i+1\end{matrix}\right|=\left|\begin{matrix}m\\i+1\end{matrix}\right|+(m-2i)\left|\begin{matrix}m\\i\end{matrix}\right|$$

于是 $g_{n,m}=n!\left|\begin{matrix}m\\m-n\end{matrix}\right|$，本题就结束了, 时间复杂度 $O(n^2)$。

代码：
```cpp
const int N=3010;
int n,m;
uint g[N<<1][N],Binom[N][N],ans,fac[N];
uint getres(int m,int n){
	static uint res,t2;static int t,a,b;
	for(res=0,t2=1,t=0,a=(m<<1),b=a-n;t<=m;++t,cadd(t2,t2),--a,--b)
		if(b>=0&&b<=(a>>1))res=(res+ull(t2)*Binom[m][t]%mod*g[a][b])%mod;
	res=ull(res)*fac[n]%mod;
	return res;
}
int main(){
	read(n),read(m);int i,j,k,nk;
	if(m>n)swap(n,m);
	for(fac[0]=i=1;i<=n;++i)fac[i]=ull(i)*fac[i-1]%mod;
	for(Binom[0][0]=i=1;i<=m;++i)for(Binom[i][0]=j=1;j<=i;++j){
		Binom[i][j]=add(Binom[i-1][j],Binom[i-1][j-1]);
	}
	for(g[0][0]=i=1;i<=(m<<1);++i)for(g[i][0]=1,j=i>>1;j;--j){
		g[i][j]=(g[i-1][j]+ull(i+1-(j<<1))*g[i-1][j-1])%mod;
	}
	for(nk=1,k=0;k<=m;nk=ull(nk)*(n-k)%mod,++k)
        ans=(ans+ull(k&1?mod-nk:nk)*Binom[m][k]%mod*getres(m-k,n-k))%mod;
	ans=ull(ans)*qpow(2,mod-1-m)%mod;
	writeln(ans);
} 
```
