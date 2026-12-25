solution of P10217 [省选联考 2024] 季风

## 解题思路

对于一步操作，我们可以认为将坐标 $(x_i,y_i)$ 向距离该点不超过 $k$ 的点作偏移，然后附加到答案上。最终要求答案所在坐标点与 $(x,y)$ 重合。

发现我们起始并不关心每一步的 $x_i'$ 和 $y_i'$ 具体是多少。可以考虑把这个偏移操作放到最后作，而这样，只需统计 $m$ 个点坐标和与标准点 $(x,y)$ 的距离不超过 $mk$ 即为合法。

现在换一个参考系，对于每一步操作，移动标准点 $(x,y)$ 到位置 $(x+x_{i\bmod n},y+y_{i\bmod n})$，使得在 $m$ 个操作之后，其距离原点 $(0,0)$ 的距离不超过 $mk$。这显然和上面的是等价的。

由于 $m$ 可以很大，不妨枚举 $i=m\bmod n$，找到最小的 $t_i$ 满足条件，则 $m=\min\{i+t_in\}$。

形式化地，令 $(tmpx,tmpy)$ 为当前标准点移动到的坐标，$sumx=\sum\limits_{i=1}^n x_i,sumy=\sum\limits_{i=1}^n y_i$。则对于每个 $i=m\bmod n$，我们需要对下面关于 $t$ 的方程求解并找到最小非负整数解。

$$
|tmpx+t\times sumx|+|tmpy+t\times sumy|\le (i+tn)k
$$

拆开绝对值，会有四种情况，以一种情况为例：

$$
tmpx+tmpy+t\times (sumx+sumy)\le ik+tnk
$$

对上式换元，记

$$
\begin{cases}
A&=tmpx+tmpy\\
B&=sumx+sumy\\
C&=i\\
D&=tn
\end{cases}
$$

则需对下式求解：

$$
A+tB\le C+tD
$$

通过对 $B$ 的正负性讨论即可求解。注意特判 $B=0$ 的情况，此时若 $C-A<0$ 则无解。

对于每个值 $i$，都需要讨论四遍情况然后得到上下界求解吗？事实上只需同时对这四种情况求上下界的交集，就能得到当前 $t$ 的最优值。因为未经讨论的剩余部分一定不优或已被刨除解集。原因是 $|a|+|b|=\max(|a+b|,|a-b|)$。

这样就可以在线性的时间内求解。

## 参考代码

```cpp
#include<iostream>
#include<cmath>
using namespace std;
#define MAXN 100005
#define inf __INT64_MAX__
typedef long double ld;
typedef long long ll;
int T,n;
ll K,X,Y,x[MAXN],y[MAXN],m;
inline void getlim(ll A,ll B,ll C,ll D,ll &uplim,ll &downlim){
    if(B==D){
        if(C-A<0) uplim=-inf;
        return;
    }
    if(B-D>0) uplim=min(uplim,(ll)floor((ld)(C-A)/(B-D)));
    else downlim=max(downlim,(ll)ceil((ld)(C-A)/(B-D)));
}
ll solve(){
    m=inf;
    ll sumx=0,sumy=0;
    for(int i=1;i<=n;i++){
        sumx+=x[i];
        sumy+=y[i];
    }
    ll tmpx=-X,tmpy=-Y;
    if(tmpx==0&&tmpy==0) return 0;
    for(int i=1;i<=n;i++){
        tmpx+=x[i];
        tmpy+=y[i];
        ll uplim=inf,downlim=0;
        getlim(tmpx+tmpy,sumx+sumy,K*i,K*n,uplim,downlim);
        getlim(tmpx-tmpy,sumx-sumy,K*i,K*n,uplim,downlim);
        getlim(-tmpx+tmpy,-sumx+sumy,K*i,K*n,uplim,downlim);
        getlim(-tmpx-tmpy,-sumx-sumy,K*i,K*n,uplim,downlim);
        if(uplim>=downlim) m=min(m,downlim*n+i);
    }
    if(m==inf) return -1;
    return m;
}
int main(){
    ios::sync_with_stdio(0);
    freopen("wind.in","r",stdin);
    freopen("wind.out","w",stdout);
    cin>>T;
    while(T--){
        cin>>n>>K>>X>>Y;
        for(int i=1;i<=n;i++) cin>>x[i]>>y[i];
        cout<<solve()<<endl;
    }
    return 0;
}
```
