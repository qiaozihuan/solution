### 思路

枚举每一个点，问题转化为求出离这个点最近与最远的点。

对于最远，可以发现离某个点最远的点一定满足下面四个条件之一：$x+y$ 最大，$x+y$ 最小，$x-y$ 最大，$x-y$ 最小。

:::info[证明]
对于点 $(x_i,y_i)$，离它最远的点可以写成这个式子：$\max_{j\not ={i}} \left|x_i-x_j\right|+\left|y_i-y_j\right|$。

根据 $\left|a\right|=\max(a,-a)$ 可以拆掉上面那个式子的绝对值。

$$
\text{原式}=\max_{j\not ={i}} \max(x_i-x_j,x_j-x_i)+\max(y_i-y_j,y_j-y_i)\\
=\max_{j\not ={i}} \max(x_i-x_j+y_i-y_j,x_i-x_j+y_j-y_i,x_j-x_i+y_i-y_j,x_j-x_i+y_j-y_i)\\
=\max_{j\not ={i}} \max(x_i+y_i-(x_j+y_j),x_i-y_i-(x_j-y_j),-x_i+y_i+(x_j-y_j),-x_i-y_i+(x_j+y_j))
$$

可以看出，$x_i$ 和 $y_i$ 不变，上面四个式子分别在 $x+y$ 最小，$x-y$ 最小，$x-y$ 最大，$x+y$ 最大时取到最大值。
:::

对于最近，按照希尔伯特曲线或 Z-order 排序。根据它们的优秀性质，离某个点曼哈顿距离近的点在它附近。直接查找前后 $60$ 个点。

由于 Z-order 计算较为简单，而且取 $55$ 个点就能过，比用希尔伯特曲线快一些，随便拿下最优解。

#### 希尔伯特曲线实现

它是这样铺满平面的：\
一阶曲线连接 $2\times 2$ 的四个点，遍历顺序为 $(0,0),(1,0),(1,1),(1,0)$，类似一个“U”。\
$i$ 阶曲线连接 $2^i\times2^i$，把整个平面分成 $2\times2$ 四个区域，这四个区域仍然按照“U”形顺序遍历，区域内按照 $i-1$ 阶曲线遍历。\
但是，如果直接把四个 $i-1$ 阶曲线放在一起，你会发现它们并不连续（想象一下把四个“U”放在一起）。\
所以要进行翻转：对左上角那块沿主对角线翻转，对右上角哪块沿副对角线翻转（等价于先沿主对角线翻转再进行平 / 垂直镜像）。\
这样处理的好处是旋转之后整个曲线的入口仍在左上角，出口仍在右上角，下一阶如果按照相同的旋转方式旋转这个曲线也能连起来。\
那么从大到小，依次判断应该进入这一阶的那一块，然后加上前面的长度，进入下一块。

#### 希尔伯特曲线代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,x,y,maxs=1,maxd=1,mins=1,mind=1;
struct point{int x,y;unsigned long long s;}a[100005];
unsigned long long hilbert(int x,int y)
{
    unsigned long long res{};
    for(int i=30;i>=0;i--)
    {
        unsigned long long v=1ULL<<i,rx=(x>>i)&1,ry=(y>>i)&1;//rx,ry为这一阶曲线的四个块中的相对位置
        res+=v*v*((3*rx)^ry);//(3*rx)^ry能正好把(0,0)(1,0)(1,1)(0,1)映射成0,1,2,3
        if(!ry)
        {
            if(rx)x=v-x-1,y=v-y-1;
            swap(x,y);
        }
    }
    return res;
}
#define dis(i,j) abs(a[i].x-a[j].x)+abs(a[i].y-a[j].y)
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)cin>>x>>y,a[i]={x,y,hilbert(x,y)};
    sort(a+1,a+n+1,[](point x,point y){return x.s<y.s;});
    for(int i=1;i<=n;i++)
    {
        if(a[i].x+a[i].y>a[maxs].x+a[maxs].y)maxs=i;
        if(a[i].x+a[i].y<a[mins].x+a[mins].y)mins=i;
        if(a[i].x-a[i].y>a[maxd].x-a[maxd].y)maxd=i;
        if(a[i].x-a[i].y<a[mind].x-a[mind].y)mind=i;
    }
    int ans=INT_MAX;
    for(int i=1;i<=n;i++)
    {
        int maxn=max({dis(i,maxs),dis(i,mins),dis(i,maxd),dis(i,mind)}),minn=INT_MAX;
        for(int j=max(1,i-60);j<=min(n,i+60);j++)if(i^j)minn=min(minn,dis(i,j));
        ans=min(ans,maxn-minn);
    }
    cout<<ans;
    return 0;
}
```

#### Z-order 实现

把希尔伯特曲线的遍历顺序从“U”形改为“Z”形并去掉旋转就得到了 Z-order 对应的莫顿曲线。这个曲线更加简单粗暴，没有保证连续。\
还是使用希尔伯特曲线的方式求出位置。对于 $i$ 阶曲线，设目标块的相对坐标为 $(rx,ry)$，拼接 $rx$ 和 $ry$ 得到的二进制数恰好就是块遍历的顺序。\
所以将两个数的二进制位交叉放置就得到了 Z-order。

#### Z-order 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,x,y,maxs=1,maxd=1,mins=1,mind=1;
struct point{int x,y;unsigned long long s;}a[100005];
unsigned long long zorder(int x,int y)
{
    unsigned long long res{};
    for(int i=30;i>=0;i--)
        res=(res<<2)|(((unsigned long long)(x>>i)&1)<<1)|((unsigned long long)(y>>i)&1);
    return res;
}

#define dis(i,j) abs(a[i].x-a[j].x)+abs(a[i].y-a[j].y)
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)cin>>x>>y,a[i]={x,y,zorder(x,y)};
    sort(a+1,a+n+1,[](point x,point y){return x.s<y.s;});
    for(int i=1;i<=n;i++)
    {
        if(a[i].x+a[i].y>a[maxs].x+a[maxs].y)maxs=i;
        if(a[i].x+a[i].y<a[mins].x+a[mins].y)mins=i;
        if(a[i].x-a[i].y>a[maxd].x-a[maxd].y)maxd=i;
        if(a[i].x-a[i].y<a[mind].x-a[mind].y)mind=i;
    }
    int ans=INT_MAX;
    for(int i=1;i<=n;i++)
    {
        int maxn=max({dis(i,maxs),dis(i,mins),dis(i,maxd),dis(i,mind)}),minn=INT_MAX;
        for(int j=max(1,i-55);j<=min(n,i+55);j++)if(i^j)minn=min(minn,dis(i,j));
        ans=min(ans,maxn-minn);
    }
    cout<<ans;
    return 0;
}
```
