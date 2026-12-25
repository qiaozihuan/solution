## 动态凸包
题解区都是离线 CDQ 分治做法，这里提供一个 set 在线维护动态凸包的做法。
## [点此看题](https://www.luogu.com.cn/problem/P3122)
### 题意转换
维护一个只加点不删点的动态凸包，多次询问一条直线是否和凸包有交点。

我们发现直接求直线和凸包的交点不可做，考虑固定直线的斜率，不断平移直线（即改变直线的 $c$ ），发现和凸包相交的所有直线是一个连续的区间，而且最上/下的两条直线和凸包恰好相切。

于是可以找见斜率为 $-\frac{a}{b}$ 的直线与凸包的两个切点，计算出 $c_{min},c_{max}$，通过判断 $c_{min} \le c \le c_{max}$ 来判断相交。

### 具体实现
考虑怎么找出和凸包的两条切线，按逆时针顺序将凸包上相邻两点的线段存起来，按极角排序，直接二分第一个斜率大于等于 $-\frac{a}{b}$ 的线段，它的起始点就是其中一个切点，画一下图就能证明，同理，按顺时针顺序可以找出另一个切点。

考虑维护动态凸包，凸包是一个直线时，直接用 vector 维护直线的两个端点，变成三角形后，我们以三角形的重心作为凸包的中心，然后开一个 set，按照和中心的极角排序。

每次加点时，先在 set 里二分出前驱和后继，用叉积不断 check 前驱和后继的合法性，如果凹进去就删掉，加点删点同时维护一下相邻两点的线段即可。


### 细节见代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define int long long
#define double long double

struct Point{
    int x,y;
    Point(){}
    Point(int x,int y):x(x),y(y){}
    Point operator+(const Point&a)const{return {x+a.x,y+a.y};}
    Point operator-(const Point&a)const{return {x-a.x,y-a.y};}
    Point operator/(int a)const{return {x/a,y/a};}
    int cross(const Point&a)const{return x*a.y-y*a.x;}
    double ang()const{return atan2(y,x);}
    double angle;
    // 按相对于重心的极角排序
    bool operator<(const Point&a)const{return angle<a.angle;}
};
typedef Point Vector;
struct Line{
    Point p;
    Vector v;
    Line(){}
    Line(Point p,Vector v):p(p),v(v){}
    // 按方向向量的极角排序
    bool operator<(const Line&a)const{return v.ang()<a.v.ang();}
};

set<Point>st;   // 维护凸包
set<Line>st2;   // 维护凸包的所有边
set<Point>::iterator nxt,pre,nnxt,ppre,t1,t2;

void ins(Point p){
    nxt=st.lower_bound(p);
    if(nxt==st.begin())pre=prev(st.end());
    else pre=prev(nxt);
    if(nxt==st.end())nxt=st.begin();

    auto del=[&](const auto&it){
        if(it==st.begin())t1=prev(st.end());
        else t1=prev(it);
        t2=next(it);
        if(t2==st.end())t2=st.begin();
        st2.erase({*t1,*it-*t1});
        st2.erase({*it,*t2-*it});
        st2.emplace(*t1,*t2-*t1);
        st.erase(it);
    };
    // check 后继
    while(true){
        nnxt=next(nxt);
        if(nnxt==st.end())nnxt=st.begin();
        if((*nxt-p).cross(*nnxt-*nxt)<=0){
            del(nxt);
            nxt=nnxt;
        }
        else break;
    }
    // check 前驱
    while(true){
        if(pre==st.begin())ppre=prev(st.end());
        else ppre=prev(pre);
        if((*pre-*ppre).cross(p-*pre)<=0){
            del(pre);
            pre=ppre;
        }
        else break;
    }
    // check 当前点
    if((p-*pre).cross(*nxt-p)>0){
        st2.erase({*pre,*nxt-*pre});
        st2.emplace(*pre,p-*pre);
        st2.emplace(p,*nxt-p);
        st.insert(p);
    }
}

double ox,oy;
vector<Point>vec;
void ins2(int x,int y){
    if(vec.size()<=3)vec.emplace_back(x,y);
    if(vec.size()==3){
        // 凸包退化成直线
        if((vec[1]-vec[0]).cross(vec[2]-vec[0])==0){
            sort(vec.begin(), vec.end(),[&](Point a,Point b){return a.x==b.x?a.y<b.y:a.x<b.x;});
            vec[1]=vec[2];
            vec.pop_back();
            return;
        }
        ox=(vec[0].x+vec[1].x+vec[2].x)/3.0l;
        oy=(vec[0].y+vec[1].y+vec[2].y)/3.0l;
        for(auto&i:vec){
            i.angle=atan2(i.y-oy,i.x-ox);
            st.insert(i);
        }
        sort(vec.begin(), vec.end());
        st2.emplace(vec[0],vec[1]-vec[0]);
        st2.emplace(vec[1],vec[2]-vec[1]);
        st2.emplace(vec[2],vec[0]-vec[2]);
    }
    else if(vec.size()>3){
        Point p(x,y);
        p.angle=atan2(y-oy,x-ox);
        ins(p);
    }
}

void solve(){
    int n,q;
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        int x,y;
        cin>>x>>y;
        ins2(x,y);
    }
    for(int i=1;i<=q;i++){
        int op,x,y,a,b,c;
        cin>>op;
        if(op==1){
            cin>>x>>y;
            ins2(x,y);
        }
        else{
            cin>>a>>b>>c;
            if(vec.size()<=3){
                // 直线时暴力
                int mx=-5e18,mn=5e18;
                for(auto p:vec){
                    mx=max(mx,a*p.x+b*p.y-c);
                    mn=min(mn,a*p.x+b*p.y-c);
                }
                if(mx<0 || mn>0)cout<<"YES"<<endl;
                else cout<<"NO"<<endl;
            }
            else{
                Line l;
                if(b!=0)l=Line(Point(0,0),Vector(b,-a));
                else l=Line(Point(0,0),Vector(0,1));
                int mn=5e18,mx=-5e18;
                auto cal=[&](){
                    auto it=st2.lower_bound(l);
                    if(it==st2.end())it=st2.begin();
                    int val=a*(*it).p.x+b*(*it).p.y;
                    mn=min(mn,val),mx=max(mx,val);
                };
                cal();
                l.v=Point(0,0)-l.v;
                cal();
                if(c<mn || c>mx)cout<<"YES"<<endl;
                else cout<<"NO"<<endl;
            }
        }
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    int T=1;
//    cin>>T;
    while(T--){
        solve();
    }
}
