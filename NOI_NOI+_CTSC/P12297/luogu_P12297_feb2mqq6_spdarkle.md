显然，有：
$$
SCORE(D_1,D_2)=\frac{\sum_{i=1}^{|D_1|}\sum_{j=1}^{|D_2|}[D_{1,i}=D_{2,j}]+[D_{1,i}>D_{2,j}]}{2|D_1||D_2|}
$$
计算是可以先排序后做到双指针线性的。

考虑到，贡献可以拆到每个点身上，那么不妨设一个值 $val$ 对 $D_1,D_2$ 的得分分别是 $(x_{val},y_{val})$，则显然只会有 $O(|D_1|+|D_2|)$ 个点，不妨设为 $(x_i,y_i)$，注意这里要乘上 $\frac{1}{|D_1|},\frac{1}{|D_2|}$。

问题 1：相当于选出一个点集 $S$，满足：

1. $\frac{\sum_{i\in S}x_i}{2|D_1||S|}\ge \frac{1}{2}$
2. $\min \frac{\sum_{i\in S}y_i}{2|D_2||S|}$

显然 $x$ 相同保留最小 $y$，且由于 $|D_1|,|D_2|$ 为定值，因此尽量选取 $x$ 大且 $y$ 小的，那么一个 $(x_1,y_1),(x_2,y_2)$ 谁更优？

等一等，这个是在干嘛？$(x_1,y_1)+(x_2,y_2)\to (\frac{x_1+x_2}{2},\frac{y_1+y_2}{2})$

相当于加法复合再取平均值，而且可以取同一元素多次，那不就变成了给所有点赋权 $w_{1}\sim w_n$，满足 $\sum w =1,w_i\ge 0$，然后复合 $n$ 个向量。

那不就是凸包嘛，所以问题转化为建立凸包后：

1. 凸包内 $x\ge 0.5$ 的 $y_{\min}$
2. 凸包内 $y\le 0.5$ 的 $x_{\max}$

建立凸包计算即可，极值点只会在凸包上。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 1050500
#define int long long 
#define db double
const db eps=1e-12;
struct node{
    db x,y;
    node(db _x=0,db _y=0){
        x=_x,y=_y;
    }
    node operator+(const node b)const {
        return node(x+b.x,y+b.y);
    }
    node operator-(const node b)const {
        return node(x-b.x,y-b.y);
    }
    db operator*(const node b)const {
        //叉积
        return x*b.y-b.x*y;
    }
}A[N],q[N];
int a[N],h,t,b[N],n,m,d[N],tot;
db calc(int val,int a[],int n){
    int p1=lower_bound(a,a+n,val)-a;
    int p2=upper_bound(a,a+n,val)-a;
    return 0.5*(p1+p2)/n;
}
db cross(node a,node b,node c){
    return (b-a)*(c-a);
}
signed main(){
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>n;for(int i=0;i<n;++i)cin>>a[i];
    cin>>m;for(int i=0;i<m;++i)cin>>b[i];
    sort(a,a+n);sort(b,b+m);
    db sco=0;
    for(int i=0;i<n;++i)sco+=calc(a[i],b,m);sco/=n;
    if(sco-0.5<-eps)swap(n,m),swap(a,b);
    for(int i=0;i<n;++i)d[++tot]=a[i],d[++tot]=a[i]+1;
    for(int i=0;i<m;++i)d[++tot]=b[i],d[++tot]=b[i]+1;
    d[++tot]=1;
    sort(d+1,d+tot+1);tot=unique(d+1,d+tot+1)-d-1;
    for(int i=1;i<=tot;++i)A[i]=node(calc(d[i],a,n),calc(d[i],b,m));
    sort(A+1,A+tot+1,[](node a,node b){return fabs(a.x-b.x)<eps?a.y<b.y:a.x<b.x;});
    h=1,t=0;//up
    for(int i=1;i<=tot;++i){
        while(h<t&&cross(q[t-1],q[t],A[i])<=0)--t;
        q[++t]=A[i];
    }
    h=t;
    for(int i=tot-1;i;--i){
        while(h<t&&cross(q[t-1],q[t],A[i])<=0)--t;
        if(i>1)q[++t]=A[i];
    }
    //case1
    db ans=1e18;h=1;
    for(int i=1;i<=tot;++i)if(A[i].x-0.5>-eps)ans=min(ans,A[i].y);
    for(int i=1;i<=t;++i){
        node a=q[i],b=q[(i==t?1:i+1)];
        if(a.x>b.x)swap(a,b);
        if(a.x<0.5&&b.x>0.5){
            //在0.5处的值
            db val=a.y+(0.5-a.x)/(b.x-a.x)*(b.y-a.y);
            ans=min(ans,val);
        }
    }
    cout<<fixed<<setprecision(15)<<ans<<" ";
    ans=-1e18;
    for(int i=1;i<=tot;++i)if(A[i].y-0.5<eps)ans=max(ans,A[i].x);
    for(int i=1;i<=t;++i){
        node a=q[i],b=q[(i==t?1:i+1)];
        if(a.y>b.y)swap(a,b);
        if(a.y<0.5&&b.y>0.5){
            db val=a.x+(0.5-a.y)/(b.y-a.y)*(b.x-a.x);
            ans=max(ans,val);
        }
    }
    cout<<ans<<"\n";
}
```
