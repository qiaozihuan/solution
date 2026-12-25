根本绷不住哇！

题目告诉我们了，假若避难所坐标 $(a,b)$，海啸参数 $\theta$ 时首次在 $(x(\theta),y(\theta))$ 接触领土，则

$$
g(\theta)=c=(x(\theta)-a)\cos\theta+(y(\theta)-b)\sin\theta
$$

我们需要最小化 $g(\theta)$ 的期望：

$$
\frac{1}{2\pi}\int_0^{2\pi}((x(\theta)-a)\cos\theta+(y(\theta)-b)\sin\theta)\text{d}\theta
$$

**注意到**，对任何固定的 $\theta$，无论如何取 $(a,b)$，$g(\theta)+g(\theta+\pi)$ 都是**定值**：

$$
\begin{aligned}
g(\theta+\pi)&=(x(\theta+\pi)-a)\cos(\theta+\pi)+(y(\theta+\pi)-b)\sin(\theta+\pi) \\
&=-(x(\theta+\pi)-a)\cos\theta-(y(\theta+\pi)-b)\sin\theta \\
g(\theta)+g(\theta+\pi)&=(x(\theta)-x(\theta+\pi))\cos\theta+(y(\theta)-y(\theta+\pi))\sin\theta
\end{aligned}
$$

从几何意义来看，这个值就是倾角为 $\theta-\frac{\pi}{2}$ 的两条直线，从两侧刚好接触多边形时，**两直线间的距离**。

考虑积分的意义，改写积分部分：

$$
\int_0^{2\pi}g(\theta)\text{d}\theta = \int_0^{\pi}(g(\theta)+g(\theta+\pi))\text{d}\theta
$$

所以 $(a,b)$ 的取值完全**不**影响积分的值，最大化 $f(a,b)$ 就是来诈骗的。

任取 $(a,b)$ 按式子计算期望即可。枚举海啸与领土的首次交点 $(x(\theta),y(\theta))$，则 $\theta$ 的可行范围为一个区间 $[l,r]$（端点的取等不重要）。此点对积分的贡献为

$$
\begin{aligned}
&\;\;\;\; \int_l^r ((x(\theta)-a)\cos\theta+(y(\theta)-b)\sin\theta)\text{d}\theta \\
&= (x(\theta)-a)\int_l^r\cos\theta\text{d}\theta + (y(\theta)-b)\int_l^r\sin\theta\text{d}\theta \\
&= (x(\theta)-a)(\sin r-\sin l)-(y(\theta)-b)(\cos r-\cos l)
\end{aligned}
$$

求和即可。

```cpp
void MoLing_qwq(){
    scanf("%d",&n);
    p.resize(n);
    for(int i=0;i<n;++i)scanf("%Lf%Lf",&p[i].x,&p[i].y);
    ans=0;
    for(int i=0;i<n;++i){
        double l=atan2l(p[i].y-p[pre(i)].y,p[i].x-p[pre(i)].x)-pi/2;
        double r=atan2l(p[nxt(i)].y-p[i].y,p[nxt(i)].x-p[i].x)-pi/2;
        while(l<r-2*pi)l+=2*pi;
        while(l>r)l-=2*pi;
        ans+=S(p[i],p[0],l,r);
    }
    printf("%.12Lf\n",ans/(2*pi));
}
```

然而还有结论：积分部分的值恰为多边形周长。默零不会这个……反正无脑算积分就力大砖飞地 AC 了！
