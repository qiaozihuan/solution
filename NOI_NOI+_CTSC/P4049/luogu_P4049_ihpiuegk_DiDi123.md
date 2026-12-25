感觉很妙的题，这里给一些简单的证明。

首先是为什么只用考虑两维，设我们有 $k$ 个三维的点 $(x_1,y_1,z_1),(x_2,y_2,z_2),\cdots ,(x_k,y_k,z_k)$，用这些点配一定系数能得到 $(a,b,c)$。设 
$$
\left\{
\begin{aligned}
t_1x_1+t_2x_2+\cdots+t_kx_k &=a\\
t_1y_1+t_2y_2+\cdots+t_ky_k &=b\\
t_1z_1+t_2z_2+\cdots+t_kz_k &=c

\end{aligned}
\right.
$$

注意到 $x_i+y_i+z_i=1,a+b+c=1$，那么有 $t_1+t_2+\cdots+t_k=1$，我们把 $c$ 和 $z_i$ 用前两维表示，有 
$$
\left\{
\begin{aligned}

& t_1x_1+t_2x_2+\cdots+t_kx_k=a\\
& t_1y_1+t_2y_2+\cdots+t_ky_k =b\\
& \sum t_i -t_1(x_1+y_1)-t_2(x_2+y_2)-\cdots-t_k(x_k+y_k) &=1-a-b

\end{aligned}
\right.
$$

发现如果前两个式子成立，则第三个式子也一定成立，故可以忽略第三位。

然后证明一下为什么三个点能配出来的点一定在这三个点的三角形内。

对于一个点，我们可以把一个点设为坐标原点，然后用向量考虑：

![图片](https://cdn.luogu.com.cn/upload/image_hosting/lebtafdo.png)

我们需要证明对于任意 $\triangle OAB$ 内的点 $D$，都存在 $\overrightarrow{OD}=x\overrightarrow{OA}+y\overrightarrow{OB}$，其中 $x+y\leq 1,x,y\geq 0$。

当 $x+y=1$ 的时候，我们知道此时的 $D$ 一定在线段 $AB$ 上。设这个点是 $C$，那么我们可以令 $\overrightarrow{OC'}=\lambda \overrightarrow{OC}(0\leq \lambda \leq 1)$，这样 $C'$ 就能取遍 $OC$ 上的所有点，并且满足 $x,y$ 的限制。那么当 $C$ 在 $AB$ 上移动时，$C'$ 就能取遍三角形内的所有点。

对于一个凸多边形，我们可以将其进行三角形分割，这样就可以得出若干个凸多边形的顶点能组成的点也在凸多边形内。

接下来我们需要考虑至少选多少个原材料代表的点能构成凸多边形使得所有的合金代表的点都在这个多边形内。我们可以将所有边定向，我们希望能选出来一组边构成一个封闭的多边形，如下图：

![图片](https://cdn.luogu.com.cn/upload/image_hosting/emaqw9n0.png)

那么我们可以对每条边考虑所有的点是否在它的**顺时针/逆时针**一侧。假设我们希望多边形为上图的逆时针多边形，则我们需要对每条选中的边，都有所有点在它的逆时针一侧。我们就可以考虑每个点到这条边两个端点的向量的夹角关系，如下图：

![tp](https://cdn.luogu.com.cn/upload/image_hosting/kkz74tfr.png)

我们需要 $0<\langle \overrightarrow{OA},\overrightarrow{OB}\rangle<\pi$，这是我们可以用到向量的**叉乘**，因为有 $\overrightarrow{a}\times \overrightarrow{b}=|\overrightarrow{a}||\overrightarrow{b}|\sin \theta$，当 $\sin \theta>0$ 时满足条件。

我们还需要特判向量共线的时候，这个时候我们可以用到**点乘**。如果两个向量的方向相同，这时候合金代表的点是在选中的线段的外面的，我们需要排除这种情况。

判断了每条边是否符合条件之后，我们再用一下 Floyd 求最小环，这样就解决问题了。
