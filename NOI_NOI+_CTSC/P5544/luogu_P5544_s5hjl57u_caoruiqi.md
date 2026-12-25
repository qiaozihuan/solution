2025/9/18 upd：不知道该改什么，但是改了很多。

# 闲话

建议删掉你谷上所有的以随机化作为正解的题目，这些题目在不懈的 hack 下几乎（就是）不可做。

所以本篇题解仅针对本题的原始数据，不要喷了（求了）。

# 正文

前置芝士——[模拟退火](https://oi-wiki.org/misc/simulated-annealing/#%E4%B8%80%E4%BA%9B%E6%8A%80%E5%B7%A7)。

## step1

先想最朴素的解法。

首先，你知道，当且仅当两个圆的圆心距离小于两园半径之和时，两圆相交；距离等于半径和时，两圆相切。

然后基本上就是板子了，写一个 dis 函数求距离，pd 函数遍历每一个建筑判断当前的炸弹坐标和半径是否合法，calc 函数遍历所有的敌人判能否炸掉计算当前答案。

一个小 tip 就是套板子的时候 exp 里面要去掉负号，因为我们这里想要答案尽量大，即 delta 尽量大，所以取正号和大于号。

### code

```cpp
//#pragma GCC target("sse,sse2,sse3,ssse3,sse4,avx,avx2,bmi,bmi2,fma")
#include<bits/stdc++.h>
using namespace std;
//char buf[1<<21],*p1=buf,*p2=buf;
//#define getchar()  (p1==p2 and (p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^'0');
        c=getchar();
    }
    return x*f;
}
inline void write(int x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
mt19937 Ran((unsigned)rand());
int n,m,R,x[15],y[15],r[15],p[1001],q[1001],ansx,ansy,ansr,ans;
int Rand(int l,int r){
    return (l+(Ran()%(r-l+1)));
}
double dis(int a,int b,int x,int y){
    return sqrt((long long)(a-x)*(a-x)+(long long)(b-y)*(b-y));
}
bool pd(int a,int b,int rr){
    for(int i=1;i<=n;i++){
        if(dis(a,b,x[i],y[i])<rr+r[i]){
            return 0;
        }
    }
    return 1;
}
int calc(int a,int b,int r){
    int res=0;
    for(int i=1;i<=m;i++){
        res+=(dis(a,b,p[i],q[i])<=r);
    }
    if(res>ans){
        ans=res;
        ansx=a;
        ansy=b;
        ansr=r;
    }
    return res;
}
void solve(){
    double t=20000.0;
    while(t>0.000001){
        int tmpx=ansx+(int)(t*(Rand(0,1)?1:-1)*Rand(1,100));
        int tmpy=ansy+(int)(t*(Rand(0,1)?1:-1)*Rand(1,100));
        int tmpr=ansr+(int)(t*0.01*(Rand(0,1)?1:-1)*Rand(1,100));
        tmpx=max((int)-2e4,min((int)2e4,tmpx));
        tmpy=max((int)-2e4,min((int)2e4,tmpx));
        tmpr=max(0,min(R,tmpr));
        if(!pd(tmpx,tmpy,tmpr)){
            t*=0.985;
            continue;
        }
        int tmp=calc(ansx,ansy,ansr);
        int delta =calc(tmpx,tmpy,tmpr)-tmp;
        if(exp(delta/t)>Ran()){
            ansx=tmpx;
            ansy=tmpy;
            ansr=tmpr;
        }
        t*=0.985;
    }
}
signed main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    n=read();
    m=read();
    R=read();
    for(int i=1;i<=n;i++){
        x[i]=read();
        y[i]=read();
        r[i]=read();
    }
    for(int i=1;i<=m;i++){
        p[i]=read();
        q[i]=read();
    }
    do{
        ansx=Rand(-2e4,2e4);
        ansy=Rand(-2e4,2e4);
        ansr=Rand(0,R);
    }while(!pd(ansx,ansy,ansr));
    ans=calc(ansx,ansy,ansr);
    while((double)clock()/CLOCKS_PER_SEC<0.9){
        solve();
    }
    write(ans);
    return 0;
}
```

兴高采烈的你提交了代码，发现分数在 $[0,20]$ 内浮动。

## step2

由于这道题的数据有点毒瘤，而且答案是一个离散的四元函数，所以普通的模拟退火很难跑出最优解（其实怎么优化也跑不出 hack，~~可以划掉了~~）。

hack 大佬可以忽略下面的。

所以考虑优化。

首先想到的是初始解的优化。上面的代码里使用随即点作为初始解导致质量过低，感性地理解下可以感觉到答案大概是在一圈建筑的内部或四角之外，因为四角不好计算，所以不妨取所有城市的重心作为初始解。

可以看图意会一下。

![](https://cdn.luogu.com.cn/upload/image_hosting/cz8g3zs3.png)

然后，$n$ 个点的重心怎么求？

设这 $n$ 个数的重心坐标为 $(x,y)$，并且设这 $n$ 个点的权重为 $m_{1},m_{2},...,m_{n}$，横坐标为 $x_{1},x_{2},...,x_{n}$，纵坐标为 $y_{1},y_{2},...,y_{n}$，则：

$$
x = \frac{x_{1}m_{1}+x_{2}m_{2}+...+x_{n}m_{n}}{m_{1}+m_{2}+...+m_{n}}
$$

$$
y = \frac{y_{1}m_{1}+y_{2}m_{2}+...+y_{n}m_{n}}{m_{1}+m_{2}+...+m_{n}}
$$

证明可以戳[这里](https://www.luogu.com.cn/article/b46g4jtw)或[这里](https://www.luogu.me/article/b46g4jtw)。

这里设这 $n$ 个点的权值都为 $1$。

```cpp
    sumx+=x[i],sumy+=y[i];//输入里加上
    if(n!=0){//注意要判0,不然会RE，因为下面要除n
        sumx/=n;
        sumy/=n;
        long long low=0,high=R,best_r=0//二分找出重心位置下的最优解
        while(low<=high){
            long long mid=(low+high)>>1;
            if(pd(sumx,sumy,mid))best_r=mid,low=mid+1;
            else high=mid-1;
        }
        if(pd(sumx,sumy,best_r))calc(sumx,sumy,best_r);
    }
```

这样优化应该能多点分。

## step3

以上优化效果并不显著，考虑特殊优化，主要针对初解的优化和退火过程。

首先从模拟退火的原理出发，在温度高时解的跳动较大，随着温度降低跳动步长逐渐缩短。

所以可以改进退火的新解生成过程为：

```cpp
        long long step=(long long)t/10+1;//根据t调整步长
        long long tmpx=ansx+(long long)((Rand(0,1)?1:-1)*Rand(1,step));//[0,1]范围随机，标识在最优解基础上向前/后跳
        long long tmpy=ansy+(long long)((Rand(0,1)?1:-1)*Rand(1,step));
        long long tmpr=ansr+(long long)((Rand(0,1)?1:-1)*Rand(1,step));
        tmpx=max((long long)-2e4,min((long long)2e4,tmpx));//控制范围
        tmpy=max((long long)-2e4,min((long long)2e4,tmpy));
        tmpr=max(0LL,min(R,tmpr));
        if(!pd(tmpx,tmpy,tmpr)){
            t*=0.985;
            continue;
        }
```

这样在开始时解尝试的范围尽可能大，接近结束时只是在当前最优解附近轻微扰动，更加合理。

再继续优化初解。

考虑在不增加太大时间复杂度的前提下，可以取每个敌人和敌人的中点，以及每个建筑旁边的安全区内的点分别优化初解。为了保险我还增加了几组随机点提高初解质量。

```cpp
    for(long long i(1);i<=m;++i){
        if(pd(p[i],q[i],R)){calc(p[i],q[i],R);continue;}
        long long low=0,high=R,best_r=0;//也是二分
        while(low<=high){
            long long mid=(low+high)>>1;
            if(pd(p[i],q[i],mid))best_r=mid,low=mid+1;
            else high=mid-1;
        }
        if(pd(p[i],q[i],best_r))calc(p[i],q[i],best_r);
    }
    for(long long i(1);i<=12*m;++i){//跑所有点的中点时间会炸，这里随了几组，为了保险可以加大前面的常数，不T就行
        long long tmp1=Rand(1,m),tmp2=Rand(1,m);
        long long cx=(p[tmp1]+p[tmp2])>>1,cy=(q[tmp1]+q[tmp2])>>1;
        long long cr=ceil(sqrt(dis(cx,cy,p[tmp1],q[tmp1])));
        if(pd(cx,cy,cr)&&cr<=R)calc(cx,cy,cr);
    }
    for(long long i(1);i<=n;++i){
        long long safe_d=r[i]+R;
        if(pd(x[i]+safe_d,y[i],R))calc(x[i]+safe_d,y[i],R);
        if(pd(x[i]-safe_d,y[i],R))calc(x[i]-safe_d,y[i],R);
        if(pd(x[i],y[i]+safe_d,R))calc(x[i],y[i]+safe_d,R);
        if(pd(x[i],y[i]-safe_d,R))calc(x[i],y[i]-safe_d,R);
    }
    for(long long i(1);i<=1000;++i){//这里也可以多跑几组，开4000～6000可能更好
        long long tmp1=Rand(-2e4,2e4),tmp2=Rand(-2e4,2e4),tmpr=Rand(0,R);
        if(pd(tmp1,tmp2,tmpr))calc(tmp1,tmp2,tmpr);
    }
```

## step4

经过这一堆玄学优化，代码的分数仍在 $[60,90]$ 内浮动，接下来就是更玄学的调参了。

由于提交过多怕被判卡评测，这里食用了楼下题解的参数，在此鸣谢。

详细的参数见代码：

### code

```cpp
#pragma GCC target("sse,sse2,sse3,ssse3,sse4,avx,avx2,bmi,bmi2,fma")
#include<bits/stdc++.h>
using namespace std;//fread快读
char buf[1<<21],*p1=buf,*p2=buf;
#define getchar()  (p1==p2 and (p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline long long read(){
    long long x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^'0');
        c=getchar();
    }
    return x*f;
}
inline void write(long long x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
long long n,m,R,x[12],y[12],r[12],p[1002],q[1002],ansx,ansy,ansr,ans,sumx,sumy;
mt19937 Ran(20060617);//初始化随机数引擎
//生成一个[l,r]内的整数
inline long long Rand(long long l,long long r){return uniform_int_distribution<long long>(l,r)(Ran);}
//dis直接返回距离的平方，防止爆精度
inline long long dis(long long a,long long b,long long x,long long y){return (long long)(a-x)*(a-x)+(long long)(b-y)*(b-y);}
inline bool pd(long long a,long long b,long long rr){
    for(long long i(1);i<=n;++i){
        long long tmp=1LL*(rr+r[i])*(rr+r[i])；//同理，用平方算距离
        if(dis(a,b,x[i],y[i])<tmp)return 0;
    }
    return 1;
}
inline long long calc(long long a,long long b,long long rr){
    long long res=0;
    long long tmp=rr*rr;//同理
    for(long long i(1);i<=m;++i)res+=(dis(a,b,p[i],q[i])<=tmp)；
    if(res>ans)ans=res,ansx=a,ansy=b,ansr=rr;
    return res;
}
void solve(){
    double t=1e12;//参数调整
    while(t>1e-10){
        long long step=(long long)t/10+1;
        long long tmpx=ansx+(long long)((Rand(0,1)?1:-1)*Rand(1,step));
        long long tmpy=ansy+(long long)((Rand(0,1)?1:-1)*Rand(1,step));
        long long tmpr=ansr+(long long)((Rand(0,1)?1:-1)*Rand(1,step));
        tmpx=max((long long)-2e4,min((long long)2e4,tmpx));
        tmpy=max((long long)-2e4,min((long long)2e4,tmpy))；
        tmpr=max(0LL,min(R,tmpr));
        if(!pd(tmpx,tmpy,tmpr)){
            t*=0.9996;//同上
            continue;
        }
        long long delta=calc(tmpx,tmpy,tmpr)-calc(ansx,ansy,ansr);
        if(exp((double)delta/t)>Ran()){
            ansx=tmpx,ansy=tmpy,ansr=tmpr;
        }
        t*=0.9996;//同上
    }
}
signed main(){
    n=read(),m=read(),R=read();
    for(long long i(1);i<=n;++i)x[i]=read(),y[i]=read(),r[i]=read(),sumx+=x[i],sumy+=y[i];
    for(long long i(1);i<=m;++i)p[i]=read(),q[i]=read();
    //if(n!=0){
        sumx/=n;
        sumy/=n;
        long long low=0,high=R,best_r=0;
        while(low<=high){
            long long mid=(low+high)>>1;
            if(pd(sumx,sumy,mid))best_r=mid,low=mid+1；
            else high=mid-1;
        }
        if(pd(sumx,sumy,best_r))calc(sumx,sumy,best_r)；
    //}
    for(long long i(1);i<=m;++i){
        if(pd(p[i],q[i],R)){calc(p[i],q[i],R);continue;}
        long long low=0,high=R,best_r=0;
        while(low<=high){
            long long mid=(low+high)>>1;
            if(pd(p[i],q[i],mid))best_r=mid,low=mid+1；
            else high=mid-1;
        }
        if(pd(p[i],q[i],best_r))calc(p[i],q[i],best_r);
    }
    for(long long i(1);i<=12*m;++i){
        long long tmp1=Rand(1,m),tmp2=Rand(1,m)；
        long long cx=(p[tmp1]+p[tmp2])>>1,cy=(q[tmp1]+q[tmp2])>>1;
        long long cr=ceil(sqrt(dis(cx,cy,p[tmp1],q[tmp1])))；
        if(pd(cx,cy,cr)&&cr<=R)calc(cx,cy,cr)；
    }
    for(long long i(1);i<=n;++i){
        long long safe_d=r[i]+R;
        if(pd(x[i]+safe_d,y[i],R))calc(x[i]+safe_d,y[i],R);
        if(pd(x[i]-safe_d,y[i],R))calc(x[i]-safe_d,y[i],R);
        if(pd(x[i],y[i]+safe_d,R))calc(x[i],y[i]+safe_d,R);
        if(pd(x[i],y[i]-safe_d,R))calc(x[i],y[i]-safe_d,R);
    }
    for(long long i(1);i<=1000;++i){
        long long tmp1=Rand(-2e4,2e4),tmp2=Rand(-2e4,2e4),tmpr=Rand(0,R);
        if(pd(tmp1,tmp2,tmpr))calc(tmp1,tmp2,tmpr);
    }
    if(!ans){
        do{
            ansx=Rand(-2e4,2e4);
            ansy=Rand(-2e4,2e4);
            ansr=Rand(0,R);
        }while(!pd(ansx,ansy,ansr));
        ans=calc(ansx,ansy,ansr);
    }
    Ran=mt19937(20060617);//同上
    solve();
    solve();
    solve();
    solve();
    Ran=mt19937(12);//同上
    solve();
    solve();
    solve();
    Ran=mt19937(chrono::steady_clock::now().time_since_epoch().count());//最后跑几次随机种子提高准确率
    while((double)clock()/CLOCKS_PER_SEC<0.85){//卡时，理论上还可以开高点
        solve();
    }
    return 0;
}
```
