什么是半平面？

我们知道在平面直角坐标系中，如果平面中有一条直线，则这条直线将这个平面分成两个部分，其中一个部分即为半平面。

半平面交就很好理解了，就是一堆半平面的交集。

那么，这个东西怎么求呢？

首先，为了方便，将这些直线按照极角（与 $x$ 轴的夹角）排序。

然后，防止在之后过程中出现不必要的问题，我们还需去重：在所有平行直线中取最左侧的直线。

之后，开始按顺序选直线，每次加入一个直线，假如，它所在位置的右侧有一个之前选过直线产生的交点，那么这个交点是无用的，则删除产生这个交点的直线，并将当前直线加入。

选直线过程可以使用双端队列，每次从队头，队尾分别弹出。

最后统计剩余的边，统计将相邻边的交点，最后叉积求面积即可。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,q[1505],sum;
double ans;
struct node{
    double x,y;
    node operator - (const node &t)const{return {x-t.x,y-t.y};}
}a[1505],p[1505];
struct lne{
    node d1,d2;
    double dx,dy;
    bool operator <(const lne &t) const{
        return fabs(atan2(dy,dx)-atan2(t.dy,t.dx))<1e-9?dx*(t.d1.y-d1.y)<dy*(t.d1.x-d1.x):atan2(dy,dx)<atan2(t.dy,t.dx);
    }
}l[1505],ln[1505];
inline double cross(node A,node B){
    return A.x*B.y-A.y*B.x;
}
inline node point(int id1,int id2){
    node A=ln[id1].d1,B=ln[id1].d2,C=ln[id2].d1,D=ln[id2].d2;
    double t=cross(C-A,D-C)/cross(B-A,D-C);
    return {A.x+t*(B.x-A.x),A.y+t*(B.y-A.y)};
}
inline bool right(int id1,int id2,int idx){
    node P=point(id1,id2);
    node A=ln[idx].d1,B=ln[idx].d2;
    double C=(B.x-A.x)*(P.y-A.y)-(B.y-A.y)*(P.x-A.x);
    return C<0;
}
void poly(){
    sort(l+1,l+1+n);
    int tot=0;
    double dxx=l[1].dx,dyy=l[1].dy,cnt=0;
    ln[++tot]=l[1];
    for(int i=2;i<=n;i++){
        if(l[i].dx*dyy==l[i].dy*dxx)continue;
        ln[++tot]=l[i];
        dxx=l[i].dx;
        dyy=l[i].dy;
    }
    int h=1,t=0;
    for(int i=1;i<=tot;i++){
        while(h<t&&right(q[t-1],q[t],i))t--;
        while(h<t&&right(q[h],q[h+1],i))h++;
        q[++t]=i;
    }
    if(h+1>=t)return;
    while(h+1<t&&right(q[t-1],q[t],q[h]))t--;
    while(h+1<t&&right(q[h],q[h+1],q[t]))h++;
    int len=0;
    for(int i=h;i<=t;i++)
        p[++len]=point(q[i],i==t?q[h]:q[i+1]);
    for(int i=1;i<=len;i++)
        cnt+=(p[i].x*p[i%len+1].y-p[i].y*p[i%len+1].x);
    cnt=fabs(cnt)/2.0;
    ans=max(ans,cnt);
}
int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        int m;
        cin>>m;
        for(int j=1;j<=m;j++)cin>>a[j].x>>a[j].y;
        for(int j=1;j<=m;j++)
            l[++sum]={a[j],a[j%m+1],a[j%m+1].x-a[j].x,a[j%m+1].y-a[j].y};
    }
    n=sum;
    poly();
    printf("%.3lf\n",ans);
    return 0;
}
```

完结撒花。
