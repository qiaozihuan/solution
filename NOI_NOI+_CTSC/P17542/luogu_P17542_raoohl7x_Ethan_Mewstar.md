## 思路
先固定一个方向 $\theta$，记
$$
u=(\cos\theta,\sin\theta),\qquad S=(a,b),\qquad X=(x,y).
$$
题目里的直线可以写成
$$
(X-S)\cdot u=c.
$$
对于固定的 $u$，这是一组法向量相同的平行线。$c$ 越大，直线就越往 $u$ 的方向移动。
海啸从 $u$ 的正方向向 $-u$ 推进，因此最先接触到多边形 $C$ 的，正是这组平行线中最靠前的那一条。换句话说，它对应的 $c$ 应该尽可能大：
$$
g(\theta)=\max_{X\in C}(X-S)\cdot u.
$$
把这个柿子展开：

$$
g(\theta)
=\max_{X\in C}(u\cdot X-u\cdot S)
=\max_{X\in C}(u\cdot X)-u\cdot S.
$$

其中

$$
h_C(u)=\max_{X\in C}(u\cdot X)
$$

就是凸集 $C$ 在方向 $u$ 上的支撑函数，也可以理解成：把多边形投影到 $u$ 方向，取最远的投影位置。

所以

$$
g(\theta)=h_C(u)-u\cdot S.
$$

带入到 $f(a,b)$ 中：

$$
f(a,b)=\frac1{2\pi}\int_0^{2\pi}g(\theta)d\theta
$$

代入上式：

$$
f(a,b)=\frac1{2\pi}\int_0^{2\pi}
\left(h_C(u)-u\cdot S\right)d\theta
$$
把 $u\cdot S$ 展开得到：
$$
u\cdot S=a\cos\theta+b\sin\theta.
$$
由于一个完整周期内正弦、余弦的积分都为 $0$，避难所位置带来的那部分会完全抵消：
$$
\int_0^{2\pi}u\cdot Sd\theta=0
$$

于是
$$
f(a,b)=\frac1{2\pi}\int_0^{2\pi}h_C(\cos\theta,\sin\theta)d\theta
$$
也就是说，只要避难所在多边形内部，它具体放在哪里都不会影响答案。

接下来只需要计算支撑函数的积分。把相反的两个方向配对：
$$
\int_0^\pi\left(h_C(\theta)+h_C(\theta+\pi)\right)d\theta
$$

方向 $\theta+\pi$ 就是 $-u$。两个支撑线之间的距离，恰好是多边形在方向 $\theta$ 上的宽度 $w(\theta)$，因此
$$
h_C(\theta)+h_C(\theta+\pi)=w(\theta).
$$
![](https://cdn.luogu.com.cn/upload/image_hosting/m960b7dl.webp)
凸几何中的周长公式告诉我们：

$$
\int_0^\pi w(\theta)d\theta=L
$$

其中 $L$ 是多边形周长。因此

$$
\int_0^{2\pi}h_C(u)d\theta=L
$$

最终答案为

$$
\frac{L}{2\pi}
$$

所以只要读入顶点，累加相邻边的长度，再除以 $2\pi$ 即可。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define double long double
int xs[200005],ys[200005];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int t;
    cin>>t;
    cout<<fixed<<setprecision(15);
    while(t--){
        int n;
        cin>>n;
        for(int i=1;i<=n;i++){
            cin>>xs[i]>>ys[i];
        }
        double len=0;
        for(int i=1;i<=n;i++){
            int j=i+1;
            if(j>n)j=1;
            int dx=xs[i]-xs[j];
            int dy=ys[i]-ys[j];
            len+=sqrtl((double)dx*dx+(double)dy*dy);
        }
        double pi=acosl(-1.0L);
        double ans=len/(2*pi);
        cout<<ans<<'\n';
    }
    return 0;
}

```
