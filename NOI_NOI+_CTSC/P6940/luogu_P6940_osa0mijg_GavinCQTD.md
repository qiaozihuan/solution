考虑先按 $x$ 坐标排一维序。如果有一个右下点可以匹配两个左上点，若匹配 $y$ 靠上的那一个，则 $y$ 靠下的那一个在后续的匹配中必然与这个矩阵相交。故结论是我们只需去匹配 $y < y_{cur}$ 的最大的 $y$，使用 set 处理就可以了。

跑完一轮匹配以后，去判断 $n$ 个矩形是否两两合法。可以发现，若两个矩形不满足条件，则一定有边界相交。分类讨论，对于两条横边界或竖边界，排序后查看每行的区间是否相交即可。横竖交叉的情况稍微难处理一点，我们跑一次扫描线，维护当前有哪些竖边界，碰到上端点时添加，遇到下端点时删除，遇到横边界查询覆盖的列区间是否有竖边界即可，树状数组或者 set 都能做。

```cpp
/***************
 - @GavinCQTD
***************/

#include <algorithm>
#include <cassert>
#include <fstream>
#include <iostream>
#include <set>
#include <tuple>
#include <vector>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using ld = long double;

ifstream fin("rectangle.in");
ofstream fout("rectangle.out");

struct point{
    int r,c,tp,id;
    bool operator<(const point& o)const {
        if(c!=o.c){
            return c<o.c;
        }
        if(tp!=o.tp){
            return tp<o.tp;
        }
        if(tp==0){
            return r>o.r;
        }
        return r<o.r;
    }
};

struct horz{
    int r,c1,c2,id;
};

struct vert{
    int c,r1,r2,id;
};

struct event{
    int c,tp,r1,r2;
    bool operator<(const event& o)const {
        if(c!=o.c){
            return c<o.c;
        }
        return tp<o.tp;
    }
};

int main(){
    int n;
    fin >> n;

    vector<point> a;
    a.reserve(2*n);
    vector<pair<int,int>> lp(n+1),rp(n+1);
    for(int i=1;i<=n;i++){
        int r,c;
        fin >> r >> c;
        a.push_back({r,c,0,i});
        lp[i] = {r,c};
    }
    for(int i=1;i<=n;i++){
        int r,c;
        fin >> r >> c;
        a.push_back({r,c,1,i});
        rp[i] = {r,c};
    }

    sort(a.begin(),a.end());

    set<tuple<int,int,int>> st;
    vector<int> ans(n+1,0);

    for(auto& p:a){
        if(p.tp==0){
            st.insert(make_tuple(p.r,p.c,p.id));
        }
        else{
            auto it=st.upper_bound(make_tuple(p.r,2000000005,2000000005));
            if(it==st.begin()){
                fout << "syntax error\n";
                return 0;
            }
            it--;
            auto [rL,cL,idL]=*it;
            ans[idL] = p.id;
            st.erase(it);
        }
    }

    if(!st.empty()){
        fout << "syntax error\n";
        return 0;
    }

    vector<horz> hr;
    vector<vert> vr;
    for(int i=1;i<=n;i++){
        int r1=lp[i].first,c1=lp[i].second,r2=rp[ans[i]].first,c2=rp[ans[i]].second;
        if(r1>r2||c1>c2){
            fout << "syntax error\n";
            return 0;
        }
        if(c1<c2){
            if(r1<r2){
                hr.push_back({r1,c1,c2,i});
                hr.push_back({r2,c1,c2,i});
                vr.push_back({c1,r1,r2,i});
                vr.push_back({c2,r1,r2,i});
            }
            else if(r1==r2){
                hr.push_back({r1,c1,c2,i});
                vr.push_back({c1,r1,r1,i});
                vr.push_back({c2,r1,r1,i});
            }
        }
        else if(c1==c2){
            if(r1<r2){
                vr.push_back({c1,r1,r2,i});
            }
            else if(r1==r2){
                vr.push_back({c1,r1,r1,i});
            }
        }
    }

    sort(vr.begin(),vr.end(),[](auto& a,auto& b){
        if(a.c!=b.c) return a.c<b.c;
        return a.r1<b.r1;
    });
    for(int i=1;i<(int)vr.size();i++){
        if(vr[i].c==vr[i-1].c&&vr[i].r1<=vr[i-1].r2){
            fout << "syntax error\n";
            return 0;
        }
    }

    sort(hr.begin(),hr.end(),[](auto& a,auto& b){
        if(a.r!=b.r) return a.r<b.r;
        return a.c1<b.c1;
    });
    for(int i=1;i<(int)hr.size();i++){
        if(hr[i].r==hr[i-1].r&&hr[i].c1<hr[i-1].c2){
            fout << "syntax error\n";
            return 0;
        }
    }

    vector<event> evs;
    for(auto& h:hr){
        evs.push_back({h.c2,0,h.r,0});
        evs.push_back({h.c1,2,h.r,0});
    }
    for(auto& v:vr){
        evs.push_back({v.c,1,v.r1,v.r2});
    }
    sort(evs.begin(),evs.end());

    set<int> ar;
    for(auto& ev:evs){
        if(ev.tp==0){
            ar.erase(ev.r1);
        }
        else if(ev.tp==2){
            ar.insert(ev.r1);
        }
        else{
            auto it=ar.lower_bound(ev.r1);
            if(it!=ar.end()&&*it<=ev.r2){
                fout << "syntax error\n";
                return 0;
            }
        }
    }

    for(int i=1;i<=n;i++){
        fout << ans[i] << "\n";
    }

    return 0;
}

```
