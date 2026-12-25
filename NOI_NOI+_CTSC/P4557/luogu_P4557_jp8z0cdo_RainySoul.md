这是咋评黑的，差不多得了。

记第一个部落点集的凸包为 $A$，第二个部落点集的凸包为 $B$，移动向量为 $C$，判断 $B+C$ 与 $A$ 是否有交。

有交的情况下也就是 $A-B$ 与 $C$ 有交，$-B$ 是将 $B$ 中所有点坐标取反后求凸包。于是直接将 $A$ 与 $-B$ 使用闵可夫斯基和合并之后判断向量 $C$ 是否在 $A-B$ 中就可以了。

怎么判断 $C$ 是不是在新的凸包内？

将新凸包中最左下的点 $now_0$ 拎出来，凸包上的所有点都按照相对 $now_0$ 的极角大小排序之后二分可以做到 $O(\log n)$ 的单次查询。就是新凸包上的每个点都与 $now_0$ 连边之后会将整个新凸包划分成若干个小三角形，二分找出当前查询的点位于哪个小三角形内，然后叉积判是不是在凸包内。

$n,m,q$ 同级，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
#define inf 1e18
using namespace std;
const int N=200010;
const double pi=acos(-1);
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}
int T,n,nn,mm,q,flag[N],startx,starty,maxnx,maxny;
struct zyx{int x,y;double tan;}a[N];
bool cmp(zyx a,zyx b){return a.x<b.x||(a.x==b.x&&a.y<b.y);}
bool cmp1(zyx a,zyx b){return a.y>b.y||(a.y==b.y&&a.x<b.x);};
bool cmp2(zyx a,zyx b){return a.tan<b.tan;}
vector<zyx> ans,now;
void sol(int f){
    if(f)n=nn;
    else n=mm;
    for(int i=1;i<=n;i++){
        if(f)a[i].x=read(),a[i].y=read();
        else a[i].x=-read(),a[i].y=-read();
    }
    sort(a+1,a+1+n,cmp);
    vector<int> v;
    v.clear();
    for(int i=1;i<=n;i++){
        int nx=a[i].x,ny=a[i].y;
        while(1){
            if((int)v.size()<=1)break;
            int xf=a[v[v.size()-2]].x,yf=a[v[v.size()-2]].y;
            int xs=a[v.back()].x,ys=a[v.back()].y;
            if((ny-ys)*(xs-xf)<(ys-yf)*(nx-xs))v.pop_back();
            else break;
        }
        v.push_back(i);
    }
    for(int i=0;i<=n;i++)flag[i]=0;
    for(int i=1;i<(int)v.size();i++)flag[v[i]]=1;
    for(int i=n-1;i>=1;i--){
        if(flag[i])continue;
        int nx=a[i].x,ny=a[i].y;
        while(1){
            if((int)v.size()<=1)break;
            int xf=a[v[v.size()-2]].x,yf=a[v[v.size()-2]].y;
            int xs=a[v.back()].x,ys=a[v.back()].y;
            if((ny-ys)*(xs-xf)<(ys-yf)*(nx-xs))v.pop_back();
            else break;
        }
        v.push_back(i);
    }
    for(int i=0;i<(int)v.size()-1;i++)
        ans.push_back((zyx){a[v[i+1]].x-a[v[i]].x,a[v[i+1]].y-a[v[i]].y,0});
    sort(a+1,a+1+n,cmp1);
    startx+=a[1].x,starty+=a[1].y;
}
void minkowski(){//合并两个凸包
    for(int i=0;i<(int)ans.size();i++)
        ans[i].tan=atan2(ans[i].y,ans[i].x);
    sort(ans.begin(),ans.end(),cmp2);
    int x=startx,y=starty;
    vector<zyx> temp;
    temp.clear();now.clear();
    for(int i=0;i<(int)ans.size();i++){
        x+=ans[i].x,y+=ans[i].y;
        temp.push_back((zyx){x,y});
    }
    int miny=inf,minx=inf,co=0;
    for(int i=0;i<(int)temp.size();i++){
        if(temp[i].y==miny){
            if(temp[i].x<minx)
                minx=temp[i].x,co=i;
        }
        else if(temp[i].y<miny)
            miny=temp[i].y,minx=temp[i].x,co=i;
    }
    for(int i=co;i<(int)temp.size();i++)now.push_back(temp[i]);
    for(int i=0;i<co;i++)now.push_back(temp[i]);
    for(int i=0;i<(int)now.size();i++){
        now[i].tan=atan2(now[i].y-now[0].y,now[i].x-now[0].x);
        if(now[i].tan==0)maxnx=max(maxnx,now[i].x);
    }
    for(int i=0;i<(int)now.size();i++)
        if(now[i].tan==now.back().tan)maxny=max(maxny,now[i].y);
}
double cross(zyx b,zyx c,zyx a) {
    return (c.x-b.x)*(a.y-b.y)-(c.y-b.y)*(a.x-b.x);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    nn=read(),mm=read(),q=read();
    sol(1);sol(0);
    minkowski();
    while(q--){
        int dx=read(),dy=read();
        double tan=atan2(dy-now[0].y,dx-now[0].x);
        if(tan<0||tan>now.back().tan){cout<<"0\n";continue;}
        if(tan==0){//特判掉边界上的点
            if(dx>maxnx)cout<<"0\n";
            else cout<<"1\n";
            continue;
        }
        if(tan==now.back().tan){
            if(dy>maxny)cout<<"0\n";
            else cout<<"1\n";
            continue;
        }
        int l=0,r=now.size()-1,z=0;
        while(l<=r){
            int mid=(l+r)>>1;
            if(tan>=now[mid].tan&&tan<=now[mid+1].tan){z=mid;break;}
            if(tan>now[mid].tan)l=mid+1;
            else r=mid-1;
        }
        if(!z)z=l;
        if(cross(now[z],now[z+1],(zyx){dx,dy})>=0)cout<<"1\n";
        else cout<<"0\n";
    }
    return 0;
}
```
