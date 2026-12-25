神秘做法。

发现我们确定生成树中点 $0$ 连出的边的形态后，外圈的环被分成若干部分，每部分是 $ck$ 条边，为了形成生成树从其中任意断一条边均可。

记 $m=n/k$，答案为 $f_{k,m}$，枚举生成树中点 $1$ 顺逆时针转遇到下一个与 $0$ 相邻的点，则有 $c$ 种可能这两个点之间包含点 $1$ 的部分有 $ck$ 条边，剩余 $(m-c)k$ 条边继续拆分成若干部分，记答案为 $g_{k,m-c}$，则列出算式：

$$f_{k,m}=\sum_{c=1}^mc\cdot ckg_{k,m-c}.$$

则对 $g$ 的求解可以直接枚举第一部分有 $ck$ 条边，得到递推式：

$$g_{k,m}=\sum_{c=1}^mckg_{k,m-c}.$$

设 $f_k$ 的 OGF 为 $F_k$，$g_k$ 的 OGF 为 $G_k$，则有

$$F_k=\dfrac{kx(1+x)}{(1-x)^3}G_k, G_k=\dfrac{kx}{(1-x)^2}G_k+1,$$

整理化简，解得

$$\begin{aligned}
F_k(x)&=\dfrac{kx(1+x)}{(1-x)(1-(2+k)x+x^2)}\\
&=-\dfrac2{1-x}+\dfrac{k\alpha^2}{(1-\alpha)^2(\alpha-x)}+\dfrac{k\beta^2}{(1-\beta)^2(\beta-x)},
\end{aligned}$$

其中 $\alpha,\beta=\frac{(2+k)\pm\sqrt{k^2+4k}}2$ 为 $1-(2+k)x+x^2=0$ 的两根，由 Vieta 定理满足 $\alpha\beta=1,\alpha+\beta=2+k$。用留数法计算 $\lim_{x\to c}(c-x)F_k(x)$ 可得到上述展开式中 $\frac1{c-x}$ 项的系数。只举 $\alpha$ 的例子计算：

$$\begin{aligned}
\lim_{x\to\alpha}(\alpha-x)F_k(x)&=\dfrac{k\alpha(1+\alpha)}{(1-\alpha)(\beta-\alpha)}\\
&=\dfrac{k\alpha^2(1+\alpha)}{(1-\alpha)(\alpha\beta-\alpha^2)}\\
&=\dfrac{k\alpha^2}{(1-\alpha)^2}.
\end{aligned}$$

故

$$\begin{aligned}
f_{k,m}&=[x^m]F_k\\
&=-2+\dfrac{k\alpha^{1-m}}{(1-\alpha)^2}+\dfrac{k\beta^{1-m}}{(1-\beta)^2}\\
&=\alpha^m+\beta^m-2,
\end{aligned}$$

其中

$$\dfrac{k\alpha^{1-m}}{(1-\alpha)^2}=\dfrac{k\beta^m}{\beta-2+\alpha}=\beta^m.$$

由于 $\alpha,\beta$ 为上述方程两根，直接矩阵快速幂求解即可。时间复杂度 $O(\log n)$，空间复杂度 $O(1)$。

Code:
```cpp
const int ntf=1e9+7;

ll n,k;
ll r[2][2],a[2][2],t[2][2];
inline void mlt(){
	t[0][0]=(r[0][0]*a[0][0]+r[0][1]*a[1][0])%ntf;
	t[0][1]=(r[0][0]*a[0][1]+r[0][1]*a[1][1])%ntf;
	t[1][0]=(r[1][0]*a[0][0]+r[1][1]*a[1][0])%ntf;
	t[1][1]=(r[1][0]*a[0][1]+r[1][1]*a[1][1])%ntf;
	r[0][0]=t[0][0],r[0][1]=t[0][1];
	r[1][0]=t[1][0],r[1][1]=t[1][1];
}inline void car(){
	t[0][0]=(a[0][0]*a[0][0]+a[0][1]*a[1][0])%ntf;
	t[0][1]=(a[0][0]*a[0][1]+a[0][1]*a[1][1])%ntf;
	t[1][0]=(a[1][0]*a[0][0]+a[1][1]*a[1][0])%ntf;
	t[1][1]=(a[1][0]*a[0][1]+a[1][1]*a[1][1])%ntf;
	a[0][0]=t[0][0],a[0][1]=t[0][1];
	a[1][0]=t[1][0],a[1][1]=t[1][1];
}inline void _qpw(ll v){
	while(v){
		if(v&1)mlt();
		car();v>>=1;
	}
}

ll ans;
inline void solve(){
	cin>>n>>k;n/=k;k%=ntf;
	r[0][0]=r[1][1]=a[1][0]=1;
	r[0][1]=r[1][0]=a[1][1]=0;
	a[0][1]=ntf-1;a[0][0]=(k+2);_qpw(n-1);
	ans=((k+2)*r[0][0]+r[0][1]*2+ntf-2)%ntf;
	cout<<ans<<"\n";
}
```
