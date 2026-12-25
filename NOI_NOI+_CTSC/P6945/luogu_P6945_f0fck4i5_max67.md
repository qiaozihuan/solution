## 题解

首先注意到 $n\le 20$，说明我们可以 $n^4$ 枚举起始点和终点，再用一些时间算出是否能从起点到达终点。那么对于一对给定的起点 $(sx,sy)$ 和终点 $(ex,ey)$，我们首先要求出可能的抛物线轨迹，然后判断是否有建筑与抛物线有交。

### Part 1.

第一步是一个物理问题：

> 设两个点 $a,b$ 的水平距离为 $d$，竖直距离为 $\Delta h$ （$H_b$ - $H_a$，$H$ 表示高度），给定速度 $v$，求解 $v$ 与水平面角度 $\theta$，使得恰好能从 $a$ 点调到 $b$ 点。

回忆一下关于抛体运动的公式：

> $x=\frac{(v+v-at)\times t}{2}=vt- \frac{1}{2}at^2$，其中 $x$ 是位移，$v$ 是初始速度，$a$ 是加速度，$t$ 是运动的时间。

那么根据将速度 $v$ 正交分解为水平速度 $v_x$ 和竖直速度 $v_y$，对于两个方向分开求解，但所用时间相同，有：
$$
t=\frac{d}{v_x}\\
\Delta H=v_y t -\frac{1}{2}gt^2\\
v_x^2+v_y^2=v^2
$$

* 一种想法是将 $t$ 作为自变量来求解，将前两个式子代到第三个式子中。

$$
\frac{d^2}{t^2}+(\frac{\Delta H}{t}+\frac{gt}{2})^2=v^2\\
\frac{g^2}{4}t^4+(g\Delta H-v^2)t^2+\Delta H^2 +d^2=0\\
at^4+bt^2+c=0\\
$$

将这个看做关于 $t^2$ 的二元一次方程，若 $\Delta \ge 0$，则可以求出 $t^2$ 的值，又因为 $t>0$，因此可以求出 $t$ 的值。不过可能的 $t$ 的值可能有两个，该如何选择呢？感受一下，我们有一条高耸的抛物线和低平的抛物线，这两个抛物线看起来不会在中间相交，感觉上我们总是可以选择高耸的一个抛物线。证明也挺简单：

> 注意到两条抛物线在起点和终点相交。设两条抛物线为 $C_1: y=a_1x^2+b_1x+c_1,C_2:y=a_2x^2+b_2x+c_2$，两式相减，得到方程 $0=(a_1-a_2)x^2+(b_1-b_2)x+(c_1-c_2)x$。注意到这是个不超过 $2$ 次的方程，由代数基本定理得，$n$ 次多项式在复数域有且仅有内有 $n$ 个根，而我们知道这方程已经有两个根：起点和终点。那么他不再会有第 $3$ 个跟，也即 $C_1$ 和 $C_2$ 不会在除了起点和终点以外的点相交。
>
> 那么对于高耸的那个抛物线，在 $x$ 坐标相同的情况下，$y$ 坐标总是更大。题目是要求我们不触碰到建筑，那么总是倾向于跳的更高。那么高耸的抛物线优于低平的抛物线。

因为时间长意味着 $v_x=\frac{d}{v_x}$ 更小，即 $\tan \theta=\frac{v_y}{v_x}$ 更大，也就是更高耸。那么我们只需选择 $t$ 最大的一个即可。

* 另一种想法是用三角函数求解，设 $v_x=v \cos \theta,v_y =v\sin \theta$，那么有：

$$
\Delta H=\frac{dv_y}{v_x}-\frac{gd^2}{2v_x^2}\\
v^2\Delta H=dv^2 \tan \theta -\frac{gd^2(\sin^2\theta +\cos^2\theta)}{2\cos^2\theta}\\
=dv^2\tan \theta -\frac{gd^2}{2}(1+\tan^2\theta)\\
\frac{gd^2}{2v^2}\tan^2\theta -d\tan \theta  + \Delta H -\frac{gd^2}{2v^2}=0
$$

跟上面同理，求解出较大的 $\tan\theta$ 即可。
$$
\frac{v_y}{v_x}=\tan\theta,v_x^2+v_y^2=v^2\\
\to v_x=\frac{v}{\sqrt {t^2+1}}
$$

* 可能可以用倍角公式做，把他化成关于 $2\theta$ 的式子，但是这需要平方，平方后会增加无用解，并且我也没有调出来，这里就不写了…

 ### Part 2.

我们现在已经知道了从起点 $(sx,sy,h_1)$ 到终点 $(ex,ey,h_2)$ 的一条抛物线，设 $l:(sx,sy,0)\to (ex,ey,0)$，因为抛物线是一个凸函数，所以对于 $l$ 经过的一个 $w\times w$ 房屋，我们只需要判断 $l$ 经过这个房屋的边界处时是否合法即可。由于房屋的边界是形如 $x=kw$ 或 $y=kw$ 的直线构成的，那么我们只需要求出 $l$ 与 $x=kw$ 和 $y=kw$ 的所有交点并逐一判断即可。

注意一下起跳是从矩形的中心起跳，需要一些小细节。下面给出我的实现以供参考。

![](https://cdn.luogu.com.cn/upload/image_hosting/e95f286y.png)



```c++
#include<bits/stdc++.h>
#define int long long 
#define db long double
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define pb push_back
using namespace std;
const int N=25,M=N*N;
const db g=9.80665,eps=1e-8,pi=-acos(-1);
int n,m,w,SX,SY;
db v;
int H[N][N];
bool vis[N][N][N][N];
int sign(db x){return x>eps?1:x<-eps?-1:0;}
db dist(db sx,db sy,db ex,db ey){return sqrtl((ex-sx)*(ex-sx)+(ey-sy)*(ey-sy));}
db sq(db x){return x*x;}
int calc(int sx,int sy,int ex,int ey)
{
    db d=w*dist(sx,sy,ex,ey);
    db h1=H[sx][sy],h2=H[ex][ey];
    db dh=h2-h1;
    db a=g*d*d/2/v/v,b=-d,c=dh+g*d*d/2/v/v;
    db delta=b*b-4*a*c;
    if(sign(delta)==-1)return 0;
    db t=max((-b+sqrtl(delta))/2/a,(-b-sqrtl(delta))/2/a);
    //求解 tan \theta
    if(sign(t)==-1)return 0;
    //因为 \theta>=0,所以要有 tan \theta >=0
    db vx=v/sqrtl(t*t+1),vy=sqrtl(sq(v)-sq(vx));
    int dx=sign(ex-sx),dy=sign(ey-sy);
    //dx 在 x 轴上的前进方向。dx=1 表示向右走，dx=-1 表示向左走
    if(dx)//如果会向 x 方向走
    {
        db k=(db)(ey-sy)/(ex-sx),ny=sy+0.5+0.5*dx*k;
        //k 表示 x 轴上向右前进一格时，y轴上的增量
        for(int nx=sx+(dx==1);nx*dx<(ex+(dx==1))*dx;nx+=dx,ny+=k*dx)
        //从 sx 走到 ex，分两种情况讨论
        //由于我的标号问题 |sx| （| 表示 x=kw 的直线）左边的 | 是 x=(sx-1)*w，右边的直线是 x=sx*w  
        //如果 sx<ex，那么 |sx| ... |ex| ,那么 nx 从左标记开始走到右标记，
        //                   ^     ^
        //如果 sx>ex，那么 |ex| ... |sx| 同理
        //                   ^     ^
        {
            int px=nx,py=floor(ny+eps);
            db lim=max(H[px-1][py],H[px][py]);
            //经过 x=k_1w 和 y=k_2w 相交的点的时候，上面这句只取了右上和左上两个屋子。
            if(sign(py-ny)==0)lim=max({lim,(db)H[px-1][py-1],(db)H[px][py-1]});
            db t=w*dist(sx+0.5,sy+0.5,nx,ny)/vx;
            //懒得求解析式了，用物理意义的时间来求高度
            db h=(vy+vy-g*t)/2*t+H[sx][sy];
            if(sign(h-lim)==-1)return 0;
        }
    }
    if(dy)
    {
        db k=(db)(ex-sx)/(ey-sy),nx=sx+0.5+0.5*dy*k;
        for(int ny=sy+(dy==1);ny*dy<(ey+(dy==1))*dy;ny+=dy,nx+=k*dy)
        {
            int px=floor(nx+eps),py=ny;
            db lim=max(H[px][py-1],H[px][py]);
            db t=w*dist(sx+0.5,sy+0.5,nx,ny)/vx;
            db h=(vy+vy-g*t)/2*t+H[sx][sy];
            if(sign(h-lim)==-1)return 0;
        }
    }
    return 1;
}
int dis[N][N];
queue<pii>q;
signed main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>m>>n>>w>>v>>SY>>SX;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cin>>H[i][j];
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)for(int a=1;a<=n;a++)for(int b=1;b<=m;b++)
        if(i!=a||j!=b)vis[i][j][a][b]=calc(i,j,a,b);
    memset(dis,0x3f,sizeof(dis));
    dis[SX][SY]=0;q.push(mk(SX,SY));
    while(!q.empty())
    {
        int x=q.front().fi,y=q.front().se;q.pop();
        for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)
            if(vis[x][y][i][j]&&dis[i][j]>dis[x][y]+1)
                dis[i][j]=dis[x][y]+1,q.push(mk(i,j));
    }
    for(int i=1;i<=n;i++,cout<<endl)for(int j=1;j<=m;j++)
    {
        if(dis[i][j]>n*m)cout<<"X ";
        else cout<<dis[i][j]<<' ';
    }
    return 0;
}
/*
2 2 442 113 2 1
981 365
394 950
*/  
```
