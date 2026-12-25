我们充分发扬人类智慧：

将所有点全部绕原点旋转同一个角度并随机平移，然后按 $x^2+y^2$ 排序。

根据数学直觉，在随机旋转后，答案中的三个点在数组中肯定不会离得太远。

所以我们只取每两个点向后的 $400$ 个点来计算答案。

根据数学直觉，三角形的周长一定不短于任意一条边的两倍。

所以如果目前确定的边不短于答案的一半，那么剪枝掉不计算答案。

这样速度快得飞起，在多测并且 $n=1000000$ 时都可以在 $30$ 秒内卡过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const double ac=acos(-1);
inline char get_char(bool op=1){
    if(op)return getchar();
    static char buf[1000000],*p1=buf,*p2=buf;
    return p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++;
}
int read(){
    int sum=0,fish=1;
    char c=get_char();
    while((c<'0'||c>'9')&&c!='-')c=get_char();
    if(c=='-')fish=-1,c=get_char();
    while(c>='0'&&c<='9')sum=sum*10+(c-'0'),c=get_char();
    return sum*fish;
}
void print(int x){
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else print(x/10),putchar(x%10+'0');
}
struct fish{
    double x,y;
}a[1000005];
bool cmp(fish a,fish b){
    return a.x*a.x+a.y*a.y<b.x*b.x+b.y*b.y;
}
double jl(fish a,fish b){
    return sqrt((a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y));
}
void mian(){
    double ans=5e9;
    int n=read();
    int mxx=0,mxy=0;
    for(int i=1;i<=n;i++)
    a[i].x=read(),a[i].y=read(),mxx=max(mxx,(int)a[i].x),mxy=max(mxy,(int)a[i].y);
    mxx=rand()*rand()%mxx;
    mxy=rand()*rand()%mxy;
    double du=rand()*ac/180.0;
    for(int i=1;i<=n;i++){
        double x=a[i].x,y=a[i].y,xx,yy;
        xx=x*cos(du)-y*sin(du);
        yy=x*sin(du)+y*cos(du);
        a[i].x=xx,a[i].y=yy;
        a[i].x+=mxx,a[i].y+=mxy;
    }
    stable_sort(a+1,a+1+n,cmp);
    #pragma GCC unroll 8
    for(int i=1;i<=n-2;i++)
    #pragma GCC unroll 8
    for(int ii=i+1;ii<=i+400&&ii<n;ii++)
    if(ans>jl(a[i],a[ii])*2){
        double flc=jl(a[i],a[ii]);
        #pragma GCC unroll 8
        for(int j=ii+1;j<=ii+400&&j<=n;j++)
        ans=min(ans,jl(a[i],a[j])+jl(a[ii],a[j])+flc);
    }
    printf("%.6lf\n",ans);
}
signed main(){
    srand(time(0));
    int t=read();
    for(int i=1;i<=t;i++)
    printf("Case #%d: ",i),mian();
    return 0;
}
//「……其他人的事情也想起来了吗？」

//「可蓉最后一次应该是十一岁秋天的那次吧？真的是很壮观的悬浮岛地图。至于潘丽宝的话……我想不太起来，她很会隐瞒这种事情。」

//「不是啦，谁在跟你讲尿床啊！」
```

---

你感到不可思议，这样粗糙且不精妙乱搞怎么能过呢？

你交了 10 发，发现一次都过不了。

你很愤怒，于是申请撤下这篇题解，结果你发现已经有一个这样的[工单](https://www.luogu.com.cn/ticket/BUTQ955135)了。

事实上，当随机种子恰为 `1778759762` 时可以稳定通过。

我觉得我有必要怀疑一下这个 fish_love_dsu 的运气了。
