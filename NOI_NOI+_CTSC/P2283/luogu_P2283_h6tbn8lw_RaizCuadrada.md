~~调红温了。~~

## 思路

显然，是半平面交的题目，不会的建议去 [P4196【模板】半平面交 / [CQOI2006] 凸多边形](https://www.luogu.com.cn/problem/P4196) 看看。

这道题等于上面那道题，这道题只给了一个多边形，取下多边形的所有边再做半平面交即可。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,q[1505];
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
void init(){
    for(int i=1;i<=n;i++)
        l[i]={a[i],a[i%n+1],a[i%n+1].x-a[i].x,a[i%n+1].y-a[i].y};
}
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
void solve(){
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
void poly(){
    init();
    solve();
}
int main(){
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i].x>>a[i].y;
    poly();
    reverse(a+1,a+1+n);
    poly();
    printf("%.2lf\n",ans);
    return 0;
}
```

完结撒花。
