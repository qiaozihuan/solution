求面积并一般是转化为更简单的交来容斥一下求。

对于一般的面积并容斥系数为 $(-1)^{i+1}$。为什么是这个数呢？因为 $\sum^n_{i=1} \binom n i (-1)^{i+1}=1$。这样我们可以保证对于一块面积，枚举所有覆盖的它的三角形的集合的子集来计算后恰好为 $1$。

本题求得面积是异或面积，但是我们可以仿照上面的做法。

对于一块面积，覆盖它的三角形数为偶数时，答案为 $0$，否则答案为 $1$。也就是说我们需要构造出一个函数 $f(x)$ 满足：

$$\sum^n_{i=1}\binom n i f(i)=[n\bmod 2=1]$$

我们根据这个式子，可以反过来递推 $f(i)$ 的值，我们有：

$$f(i)=(n \bmod 2)-\sum^{i-1}_{k=1}\binom ik f(k)$$

直接预处理 $f$ 然后算出面积交直接乘上 $f$ 即可。

#### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n;
struct P{
    int x,y;
};
struct T{
    int x,y,r;
}a[15];
int chk(T t,P p){
    return p.x>=t.x&&p.y>=t.y&&p.x+p.y<=t.x+t.y+t.r;
}
double getS(T t){
    return (double)t.r*t.r/2.0;
}
T getc(T t1,T t2){
    if(chk(t1,P{t2.x,t2.y})||chk(t1,P{t2.x+t2.r,t2.y})||chk(t1,P{t2.x,t2.y+t2.r}))swap(t1,t2);
    if(chk(t2,P{t1.x,t1.y})&&chk(t2,P{t1.x+t1.r,t1.y})&&chk(t2,P{t1.x,t1.y+t1.r}))return t1;
    if(chk(t2,P{t1.x,t1.y}))return T{t1.x,t1.y,t2.y+t2.r-t1.y-(t1.x-t2.x)};
    else if(chk(t2,P{t1.x+t1.r,t1.y}))return T{t2.x,t1.y,t1.x-t2.x+t1.r};
    else if(chk(t2,P{t1.x,t1.y+t1.r}))return T{t1.x,t2.y,t1.y-t2.y+t1.r};
    return T{0,0,0};
}
int f[15];
int C[15][15];
double ans;
signed main(){
    cin>>n;
    for(int i=1;n>=i;i++)cin>>a[i].x>>a[i].y>>a[i].r;
    for(int i=0;n>=i;i++)C[i][0]=1;
    for(int i=1;n>=i;i++)
        for(int j=1;n>=j;j++)C[i][j]=C[i-1][j]+C[i-1][j-1];
    for(int i=1;n>=i;i++){
        for(int j=i-1;j;j--)
            f[i]-=C[i][j]*f[j];
        if(i&1)f[i]++;
    }
    for(int S=1;(1<<n)>S;S++){
        T t=T{0,0,10000001};
        for(int i=1;n>=i;i++)
            if(S&(1<<(i-1)))t=getc(t,a[i]);
        ans+=(double)f[__builtin_popcount(S)]*getS(t);
    }
    printf("%.1lf",ans);
    return 0;
}
```
