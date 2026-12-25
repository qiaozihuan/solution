### 思路

前进和转向各自只会持续一个连续的时间区间。两段时间重合时，气垫船以恒定速度和恒定角速度运动，轨迹是一段圆弧，其半径固定为 $r=v/w$。

将总时间乘以 $v$，可以把所有费用统一成“等效路程”：直线运动长度仍是实际长度，转过角度 $\theta$ 所需的时间乘以 $v$ 后是 $r\theta$。最后求出最小等效路程，再除以 $v$ 即为答案。

顺时针轨迹关于 $X$ 轴反射后就是逆时针轨迹。因此下面统一按逆时针推导，目标纵坐标记为 $Y$；分别代入 $Y=y$ 和 $Y=-y$，即可覆盖两个转向方向。

#### 两种可能的轨迹结构

最优方案不会在开始操作前空等，也不会在已经到达目标后继续转向。于是只需比较哪一个操作先开始。

若先开始前进，气垫船先沿 $X$ 轴正方向直行；开始转向后走圆弧；若提前停止转向，则按圆弧末端的切线继续直行。轨迹为“直线—圆弧—直线”。若先开始转向，则先原地转过一段角度，开始前进后走圆弧，停止转向后再直行，轨迹为“原地转向—圆弧—直线”。转向完全结束后才开始前进，是后一类中圆弧长度为零的退化情况。

这两类已经覆盖全部方案：前进区间和转向区间各自连续，较早开始的区间在重合部分之前只产生第一段，重合部分产生圆弧，重合结束后只可能留下前进产生的最后一段直线。

转向或圆弧都不需要达到 $2\pi$。原地多转一整圈不会改变朝向，运动中多走一整圈也不会改变位置和朝向，删掉这一圈一定更快。因此，下面出现的单段转角都只需考虑 $[0,2\pi)$。

##### 先前进

设第一段和最后一段直线长度分别为 $a,b$，圆弧转角为 $\theta$。圆弧起点朝向 $X$ 轴正方向，因此终点坐标满足

$$
\begin{aligned}
x&=a+r\sin\theta+b\cos\theta,\\
Y&=r(1-\cos\theta)+b\sin\theta.
\end{aligned}
$$

固定 $\theta$ 后，$a,b$ 都由这两个等式唯一确定。只有 $a,b\ge 0$ 时，这个角度才对应合法轨迹。其等效路程为 $L_1=a+b+r\theta$。

当 $\sin\theta\ne 0$ 时，由第二个等式求出 $b$，再代回第一个等式，可以把目标函数化为

$$
L_1(\theta)=x+r\theta+(Y-2r)\tan\frac{\theta}{2}.
$$

合法角度会组成若干连续区间。区间内部的最小值满足 $L_1'(\theta)=0$，区间端点则一定有 $a=0$ 或 $b=0$。因此只需检查以下有限类候选：

- $a=0$ 时，由坐标式消去 $b$，得到 $x\sin\theta+(r-Y)\cos\theta=r$；
- $b=0$ 时，得到 $\cos\theta=1-Y/r$；
- $a,b>0$ 且取到内部极值时，

$$
L_1'(\theta)=r+\frac{Y-2r}{2\cos^2(\theta/2)}=0;
$$

- $\sin\theta=0$ 的退化角度单独检查。$\theta=0$ 是直接向前直行；$\theta=\pi$ 只有在 $Y=2r$ 时可能成立，此时最短的两段直线总长为 $|x|$。

形如 $A\sin\theta+B\cos\theta=C$ 的方程至多有两个根，可以用 `atan2` 和 `asin` 直接求出。每个候选角重新代入原坐标式检查 $a,b\ge 0$，即可避免分类公式在退化位置产生误差。

##### 先转向

设原地转角为 $\alpha$，圆弧转角为 $\theta$，最后一段直线长度为 $b$，最终朝向为 $\varphi=\alpha+\theta$。圆弧从方向 $\alpha$ 转到方向 $\varphi$，所以

$$
\begin{aligned}
x&=r(\sin\varphi-\sin\alpha)+b\cos\varphi,\\
Y&=r(\cos\alpha-\cos\varphi)+b\sin\varphi.
\end{aligned}
$$

将第一个式子乘 $\sin\varphi$、第二个式子乘 $\cos\varphi$ 后相减，可以消去 $b$。再利用 $\alpha=\varphi-\theta$，得到

$$
x\sin\varphi-Y\cos\varphi=r(1-\cos\theta).
$$

沿最终方向投影，则有 $b=x\cos\varphi+Y\sin\varphi-r\sin\theta$。原地转向和圆弧的总转角正好是 $\varphi$，因此等效路程为 $L_2=r\varphi+b$。

在 $\alpha>0$、$b>0$、$\sin\theta\ne 0$ 的内部位置，对约束式做隐式求导，可以得到

$$
\frac{dL_2}{d\varphi}=-b\cot\theta.
$$

所以内部极值只可能出现在 $\theta=\pi/2$ 或 $3\pi/2$。其余候选来自可行域边界和求导时除去的退化角度：

- $\theta=0$，即先原地转到目标方向，再直线前进；
- $\alpha=0$，这正是上一类中 $a=0$ 的“圆弧—直线”，已经检查过；
- $b=0$。记目标到原点的距离为 $d$、极角为 $\delta$，圆弧弦长给出 $d=2r\sin(\theta/2)$，弦的方向给出 $\varphi\equiv\delta+\theta/2\pmod{2\pi}$；
- $\theta=\pi$，这是 $\sin\theta=0$ 且圆弧不为空的情况，需要单独检查；
- $\theta=\pi/2$ 和 $3\pi/2$，对应内部极值。

后三个固定角度下，约束式都可写成 $d\sin(\varphi-\delta)=r(1-\cos\theta)$，同样至多产生两个候选 $\varphi$。由于 $\alpha=\varphi-\theta$ 必须属于 $[0,2\pi)$，代码选择不小于 $\theta$ 的最小同余角，再用原式检查 $b\ge 0$。

至此，两种时间顺序中的每个连续可行区间都只可能在区间端点、内部驻点或三角函数的退化位置取得最小值，而这些位置已经全部列出。枚举 $Y=y,-y$ 后取所有合法候选中的最小值，就不会遗漏顺时针或逆时针的最优方案。

### 复杂度分析

候选角数量为常数，每个候选只进行常数次三角函数与坐标检查，因此时间复杂度为 $O(1)$，空间复杂度为 $O(1)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const double PI=acos(-1.0),INF=1e100,EPS=1e-8;
double x,y,v,w,r,ans=INF;

double norm(double a){
    a=fmod(a,2*PI);
    if(a<0) a+=2*PI;
    return a;
}

// 先前进：直线 a、圆弧 th、直线 b
void pathA(double yy,double th){
    th=norm(th);
    double s=sin(th),c=cos(th),len;
    if(abs(s)<1e-10){
        if(th<1e-7&&abs(yy)<EPS&&x>-EPS) len=max(0.0,x);
        else if(abs(th-PI)<1e-7&&abs(yy-2*r)<EPS*(1+r)) len=abs(x)+r*PI;
        else return;
    }else{
        double b=(yy-r*(1-c))/s;
        double a=x-r*s-b*c;
        if(a<-EPS||b<-EPS) return;
        len=max(0.0,a)+max(0.0,b)+r*th;
    }
    ans=min(ans,len/v);
}

// 先转向：原地转 al、圆弧 th、直线 b，ph=al+th
void pathB(double yy,double th,double ph){
    double al=ph-th;
    if(al<-EPS||al>2*PI+EPS) return;
    double q=x*sin(ph)-yy*cos(ph)-r*(1-cos(th));
    if(abs(q)>EPS*(1+hypot(x,yy)+r)) return;
    double b=x*cos(ph)+yy*sin(ph)-r*sin(th);
    if(b<-EPS) return;
    ans=min(ans,(r*ph+max(0.0,b))/v);
}

void rootsA(double yy,double a,double b,double c){
    double d=hypot(a,b);
    if(d<EPS||abs(c)>d+EPS) return;
    double z=asin(clamp(c/d,-1.0,1.0)),t=atan2(b,a);
    pathA(yy,z-t);
    pathA(yy,PI-z-t);
}

void solve(double yy){
    double d=hypot(x,yy),ang=norm(atan2(yy,x));
    pathA(yy,0);
    pathA(yy,PI);

    // a=0：圆弧后接直线
    rootsA(yy,x,r-yy,r);

    // b=0：直线后接圆弧
    double c=1-yy/r;
    if(c>-1-EPS&&c<1+EPS){
        double t=acos(clamp(c,-1.0,1.0));
        pathA(yy,t);
        pathA(yy,2*PI-t);
    }

    // a,b 都为正时的一阶条件
    if(yy>0&&yy<2*r){
        double t=2*acos(sqrt((2*r-yy)/(2*r)));
        pathA(yy,t);
        pathA(yy,2*PI-t);
    }

    // 只原地转向，再直线前进
    pathB(yy,0,ang);

    // 最后一段直线长度为 0
    if(d<2*r+EPS){
        double t=2*asin(clamp(d/(2*r),-1.0,1.0));
        for(double th:{t,2*PI-t}){
            double ph=norm(ang+th/2);
            if(ph<th-EPS) ph+=2*PI;
            pathB(yy,th,ph);
        }
    }

    // 内部极值，并单独检查 th=PI
    for(double th:{PI/2,PI,3*PI/2}){
        double q=r*(1-cos(th));
        if(q>d+EPS) continue;
        double z=asin(clamp(q/d,-1.0,1.0));
        for(double ph:{ang+z,ang+PI-z}){
            ph=norm(ph);
            if(ph<th-EPS) ph+=2*PI;
            pathB(yy,th,ph);
        }
    }
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin>>x>>y>>v>>w;
    r=v/w;
    solve(y);
    solve(-y);
    cout<<fixed<<setprecision(10)<<ans<<'\n';
    return 0;
}
```
