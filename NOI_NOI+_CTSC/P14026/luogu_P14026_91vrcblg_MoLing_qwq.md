## $0$

来做简单的计算几何题。

题意：

![charged-attack](https://cdn.luogu.com.cn/upload/image_hosting/5uligv8y.png)

水龙王正在进行转圈重击，位于 $(0,0)$，初始面对 $(x_0,y_0)$，旋转方向逆时针，角速度 $w=1\text{rad}/s$，攻击范围如上图，宽度 $2d$，秒均伤害视为 $1$。

有一个怪物的形状是个凸多边形，其受到伤害当且仅当多边形与水龙的攻击范围有交。求前 $t$ 秒怪物受到的总伤害。

容易注意到每一圈中攻击的命中恰形成一个时间段，于是计算出这个时间段 $[l,r]$，就可以算伤害了。

思路就是这么简单，但是实现的细节可就多了。

## $1$

前置知识：解析几何，复数，三角函数等高中数学知识。

给定的初始方位 $(x_0,y_0)$ 并不重要。可以将怪物位置绕原点旋转，以此钦定那维莱特初始朝着 $x$ 轴正方向。

为了方便旋转，将平面直角坐标系视为复平面。

考虑 $-\alpha$ 为 $x_0+iy_0$ 的辐角，将怪物旋转 $\alpha$ 即可。对于一个点 $(x,y)$，旋转 $\alpha$ 后，由

$$
(x+yi)(\cos\alpha+i\sin\alpha)=(x\cos\alpha-y\sin\alpha)+i(x\sin\alpha+y\cos\alpha)
$$

因此被旋转到了 $(x\cos\alpha-y\sin\alpha,x\sin\alpha+y\cos\alpha)$。

```
da=-atan2(_y,_x);
for(int i=1;i<=n;++i){
    scanf("%d%d",&_x,&_y);
    x[i]=_x*cos(da)-_y*sin(da);
    y[i]=_x*sin(da)+_y*cos(da);
}
```

接下来就要计算，攻击命中的时间段的边界 $l,r$ 了。直接模拟转圈重击似乎不太行，需要用数学方法计算。

计算 $l,r$ 是类似的。称那维莱特左手方向的攻击范围边界为左边界，反之为右边界。那么 $l$ 一定是左边界碰到多边形某个顶点的时刻，$r$ 则是右边界碰顶点的时刻。

![](https://cdn.luogu.com.cn/upload/image_hosting/70zd8c72.png)

考虑记 $l$ 为怪物进入水龙攻击范围时，水龙的攻击方向，使用弧度制。对多边形的每个点 $(x_i,y_i)$，计算左边界碰到该顶点时，**水龙的方位角** $l_i$。由于一个顶点进入攻击范围意味着伤害计算开始，因此只需令 $l=\min_{i=1}^n\{l_i\}$ 就可以了……吗？

由于辐角是在**模 $2\pi$ 意义下**考虑的，因此较小的 $l_i$ 并不意味着更早地被水龙命中。若令 $x$ 轴正方向的方位角为 $0$，逆时针为方位角增加的方向，考虑怪的位置如下图：

![across-x+](https://cdn.luogu.com.cn/upload/image_hosting/vh45wxmj.png)

怪物在左边界进入 $C$ 至右边界离开 $B$ 期间受伤害。然而 $l_C>l_B>l_A$，$l_C$ 并非最小。根本原因是，怪物的位置跨过了 $x$ 轴**正半轴**，导致 $x$ 轴下方的 $l_i$ 值比上方的大。

不过如果令 $l_A,l_B$ 都增加 $2\pi$，那么就有 $l_B>l_A>2\pi>l_C$，现在取 $l=\min\{l_i\}$ 就对了。同理地，对跨过 $x$ 轴正半轴的多边形，**让 $x$ 轴上方的 $l_i$ 加 $2\pi$**，就可以让 $l_i$ 的大小正确地反映方位角的关系。

于是问题变为，判断何时，哪些 $l_i$ 要被加 $2\pi$。

## $2$

简而言之就是厘清位置关系。不妨先考虑一个简化问题：凸多边形内部不含原点时，求出凸多边形的每个顶点，在复平面上的辐角 $a_i$，不过要求 $a_i$ 的大小关系满足：若一条以原点为端点的射线绕原点逆时针转圈，则射线扫过多边形时，**$a_i$ 小的先被扫过**，$a_i$ 大的后被扫过。

先令 $a_k$ 为 $x_k+iy_k$ 的辐角主值，即要求 $a_k\in [0,2\pi)$。这时如果多边形与 $x$ 轴正半轴无交那么 $\{a_k\}$ 已经合题，否则将 $x$ 轴上方的 $a_i$ 加 $2\pi$ 即可。

考虑如何判断多边形与 $x$ 轴正半轴是否有交。由于多边形是**凸的**，因此过原点的射线转一圈的过程中，**扫过多边形时经过的角度一定 $<\pi$**。于是，可以计算 $\Delta a=\max\{a_k\}-\min\{a_k\}$ 的值。

容易推出，如果 $\Delta a<\pi$，那么 $\Delta a$ 就是射线扫过多边形的角度，且多边形与 $x$ 轴正半轴无交；如果 $\Delta a>\pi$，那么 $2\pi-\Delta a$ 是射线扫过多边形的角度，多边形与 $x$ 轴正半轴有交，这时一个点 $P$ 在 $x$ 轴上方当且仅当 $a_P<\pi$，给这些 $a_P$ 加 $2\pi$ 即可。

不过笔者实际实现时，用了值域 $(-\pi,\pi]$ 的 `atan2` 函数求辐角，因此实现与上述描述稍有不同。

```cpp
for(int i=1;i<=n;++i)a[i]=atan2(y[i],x[i]);
mn=4,mx=-4;
for(int i=1;i<=n;++i)mn=min(mn,a[i]),mx=max(mx,a[i]);
if(mx-mn>pi){for(int i=1;i<=n;++i)if(a[i]<0)a[i]+=2*pi;}
```

接下来，让我们利用 $a_i$ 求出 $l_i$，使得水龙转某一圈时，总是**先命中 $l_i$ 较小的点**，再命中 $l_i$ 较大的点。我们可以抽象出一个几何图形：

![tangent](https://cdn.luogu.com.cn/upload/image_hosting/i5pc1fcf.png)

如图，$O$ 为原点，当水龙的方位角为 $\angle XOP$ 时左边界恰碰到 $A$ 点。从 $O$ 向左边界做垂线，垂足为 $T$。由 $OP$ 平行于左边界，故 $OT\perp OP$。

由题可知，$OT=d$，$OA=\sqrt{x_A^2+y_A^2}=f$。由勾股定理 $OA^2=OT^2+AT^2$，故 $AT=\sqrt{f^2-d^2}=e$。于是 $\tan\angle AOT=\dfrac{AT}{TO}=\dfrac{e}{d}$，可用 `atan2` 函数求出 $\angle AOT$，记为 $\gamma$。

而 $A(x_A,y_A)$，$A$ 的辐角，即有向角 $\angle XOA$，也可以用 `atan2(y,x)` 求出，记为 $\alpha$。于是有向角 $\angle XOT=\alpha+\gamma$。又由 $\angle POT=90\degree=\dfrac{\pi}{2}$，故 $\angle XOP=\alpha+\gamma-\dfrac{\pi}{2}$。这就是 $l_i$ 的值。

```cpp
double calcl(double x,double y){
    double f=sqrt(x*x+y*y),e=sqrt(f*f-d*d);
    return atan2(y,x)+atan2(e,d)-pi/2;
}
```

## $3$

然而，这样求出的 $l_i$ 不能保证性质：水龙转某一圈时，**先命中 $l_i$ 较小的点**，再命中 $l_i$ 较大的点。怎么办呢？

![tangent](https://cdn.luogu.com.cn/upload/image_hosting/i5pc1fcf.png)

这时 $a_i$ 的值就起作用了。前面求出的 $a_i$ 保证了，射线逆时针扫过多边形时，**$a_i$ 小的先被扫过**，$a_i$ 大的后被扫过。考虑 $a_i$ 是 $A$ 的辐角，而 $l_i$ 是 $P$ 的辐角。如果 $l_i$ 的大小也遵循相对位置，那么 $a_i$ 与 $l_i$ 应相差 $\angle POA$。

而 $\angle POA=90\degree-\angle AOT$，$\angle AOT$ 是直角三角形 $\triangle AOT$ 的非直角内角，因此 $\angle POA\in [0,\dfrac{\pi}{2}]$。也就是说，我们求出的 **$l_i$ 与 $a_i$ 相差应不超过 $\dfrac{\pi}{2}$**。确定了 $l_i$ 模 $2\pi$ 的值之后，这样的 $l_i$ 是唯一的，并且不难证明这样的 $l_i$ 符合了较小的 $l_i$ 先被命中这一性质。

```cpp
double eq(double a,double s){
    while(a-s<-pi)a+=2*pi;
    while(a-s>pi)a-=2*pi;
    return a;
}
double calcl(double x,double y,double a){
    double f=sqrt(x*x+y*y),e=sqrt(f*f-d*d);
    return eq(atan2(y,x)+atan2(e,d)-pi/2,a);
}
double calcr(double x,double y,double a){
    double f=sqrt(x*x+y*y),e=sqrt(f*f-d*d);
    return eq(atan2(y,x)-atan2(e,d)+pi/2,a);
}
```

现在令 $l=\min\{l_i\}$，这个 $l$ 就是正确的，水龙在一圈内首次命中怪物的时间了。同理 $r_i$ 和 $r$ 也能被求出了。

考虑统计答案。为了减少分类讨论，将 $l,r$ 归约到 $[0,2\pi)$ 之间。注意这样可能导致 $l>r$。设在 $t$ 秒内那维莱特可以转 $k$ 圈加 $a$ 弧度（$a\in [0,2\pi)$）。

如果 $l\le r$，那么在一圈 $[0,2\pi)$ 中，方位角在 $[l,r]$ 之中时可以命中怪物。$k$ 整圈造成 $k(r-l)$ 点伤害，余下 $a$ 弧度造成 $\min\{a,r\}-\min\{a,l\}$ 点伤害。

如果 $l>r$，那么在一圈 $[0,2\pi)$ 中，方位角在 $[0,r]\cup[l,2\pi)$ 之中时可以命中怪物。$k$ 整圈造成 $k(2\pi-l+r)$ 点伤害，余下 $a$ 弧度造成 $\min\{a,r\}+\max\{0,a-l\}$ 点伤害。

```cpp
l=8,r=-8;
for(int i=1;i<=n;++i){
    l=min(l,calcl(x[i],y[i],a[i]));
    r=max(r,calcr(x[i],y[i],a[i]));
}
l=eq(l,pi),r=eq(r,pi);
if(l<r)ans=rnd*(r-l)+min(t,r)-min(t,l);
else ans=rnd*(2*pi-l+r)+min(t,r)+max(0.,t-l);
```

综上，做完了。时间复杂度 $O(n)$。
