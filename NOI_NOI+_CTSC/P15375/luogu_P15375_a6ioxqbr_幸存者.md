没对上出题人脑电波，于是有了这个可能更难想的做法。

首先把取模转为除法下取整，也就是说我们只需要对每对 $x\in[0,n],y\in[0,m]$（这里扩展到 $0$ 是为了后面方便），求出 $\lfloor\dfrac{\prod\limits_{i=1}^xa_i}{\prod\limits_{j=1}^xb_j}\rfloor\bmod p$（其中 $p$ 是 $998244353$ 乘一个大质数，且 $p>10^{18}$），下面我们将其记为 $g_{x,y}$。

$x=0$ 或 $y=0$ 时是简单的，当 $x,y\ge1$ 时，考虑利用 $g_{x-1,y}$ 和 $g_{x,y-1}$ 推出 $g_{x,y}$。

具体地，考虑下取整的性质，容易得到在模 $p$ 意义下 $g_{x,y}\in[a_xg_{x-1,y},a_xg_{x-1,y}+a_x)$。

另一方面，假设 $g_{x,y-1}$ 在模 $p$ 前是 $g_{x,y-1}+tp$（其中 $t\in\mathbb{N}$），那么 $g_{x,y}$ 在模 $p$ 前也就是 $\lfloor\dfrac{g_{x,y-1}+tp}{a_y}\rfloor=\lfloor\dfrac{g_{x,y-1}+(t\bmod a_y)p}{a_y}\rfloor+\lfloor\dfrac{t}{a_y}\rfloor p$，又 $g_{x,y-1}+(t\bmod a_y)p<a_yp$，于是 $g_{x,y}=\lfloor\dfrac{g_{x,y-1}+(t\bmod a_y)p}{a_y}\rfloor$。

这个式子可能会得到 $a_y$ 个不同的值，但它们两两的差在模 $p$ 意义下都 $\ge\lfloor\dfrac{p}{a_y}\rfloor>10^9\ge a_x$，因此只有一个会落在 $[a_xg_{x-1,y},a_xg_{x-1,y}+a_x)$ 内，这样我们就得到了唯一的 $g_{x,y}$。

时间复杂度 $O(nm)$。
