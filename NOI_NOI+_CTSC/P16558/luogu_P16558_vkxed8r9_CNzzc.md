## 观察

考虑如果某个时刻存在一个合法区间，那么这个区间一定可以平移到一段为人的情况。

这样可以避免枚举 $[0,L]$ 为左端点。

## 思路

考虑枚举第 $i$ 个人作为合法区间左端点。

由于直接求合法时间段比较难，正难则反，考虑求每个人的非法时间段。

再枚举所有人，求得这个人落在 $(x_i,x_i+c)$ 的时间段，并对所有时间段求并集，就是第 $i$ 个人的非法时间段。

再对每个人 $i$ 的非法时间段求补集，就是合法时间段，最后取并集即为所有人的合法时间段。

## 时间复杂度

时间复杂度为 $O(n^2+q)$。

## 参考实现

实现细节比较多，要注意讨论左端点有可能在 0 处的情况。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
#define pr(x) pair<x,x>
#define up(i,j,k,l) for(int i=j;i<=k;i+=l)
#define down(i,j,k,l) for(int i=j;i>=k;i-=l)
using namespace std;
const int CNZZC=0;
const int N=1e3+10,INF=1e9;
int n,c,l;
struct node{
    int x,v;
};
node a[N];
struct qj{
    int l,r;
};
int fr(int x,int y)
{
    int q=x/y,r=x%y;
    if(r<0){
        q--;
    }
    return q;
}
int cl(int x,int y)
{
    return -fr(-x,y);
}
qj gethf(int x,int v,int low,int high)
{
    if(low>high){
        return {1,0};
    }
    int t;
    if(v<0){
        t=low;
        low=-high;
        high=-t;
        x=-x;
        v=-v;
    }
    if(v==0){
        if(low<=x && x<=high){
            return {0,INF};
        }
        else{
            return {1,0};
        }
    }
    int l=cl(low-x,v),r=fr(high-x,v);
    l=max(l,0);
    r=min(r,INF);
    if(l>r){
        return {1,0};
    }
    else{
        return {l,r};
    }
}
qj mg(qj x,qj y)
{
    qj res={max(x.l,y.l),min(x.r,y.r)};
    if(res.l>res.r){
        return {1,0};
    }
    else{
        return res;
    }
}
vector<qj> safe;
int q; 
void solve()
{
    cin>>n>>c>>l;
    up(i,1,n,1){
        cin>>a[i].x>>a[i].v;
    }
    qj xz,cur;
    vector<qj> tmp;
    int t;
    up(i,0,n,1){
        xz=gethf(a[i].x,a[i].v,0,l-c);
        if(xz.l>xz.r){
            continue;
        }
        tmp.clear();
        up(j,1,n,1){
            cur=gethf(a[j].x-a[i].x,a[j].v-a[i].v,1,c-1);
            cur=mg(cur,xz);
            if(cur.l<=cur.r){
                tmp.push_back(cur);
            }
        }
        sort(tmp.begin(),tmp.end(),[&](qj i,qj j){
            if(i.l==j.l){
                return i.r<j.r;
            }
            else{
                return i.l<j.l;
            }
        });
        t=xz.l;
        for(auto bl:tmp){
            if(bl.r<t){
                continue;
            }
            if(bl.l>t){
                safe.push_back({t,bl.l-1});
            }
            t=max(t,bl.r+1);
            if(t>xz.r){
                break;
            }
        }
        if(t<=xz.r){
            safe.push_back({t,xz.r});
        }
    }
    sort(safe.begin(),safe.end(),[&](qj i,qj j){
        if(i.l==j.l){
            return i.r<j.r;
        }
        else{
            return i.l<j.l;
        }
    });
    vector<qj> hb;
    for(auto bl:safe){
        if(hb.empty() || bl.l>hb.back().r+1){
            hb.push_back(bl);
        }
        else{
            hb.back().r=max(hb.back().r,bl.r);
        }
    }
    cin>>q;
    int pos=0;
    int tm;
    up(i,1,q,1){
        cin>>tm;
        while(pos<(int)hb.size() && hb[pos].r<tm){
            pos++;
        }
        if(pos<(int)hb.size() && hb[pos].l<=tm && tm<=hb[pos].r){
            cout<<'Y';
        }
        else{
            cout<<'N';
        }
        cout<<endl;
    }
    return;
}
int main()
{
    //ios::sync_with_stdio(false);
    //cin.tie(0);
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    int _=1;
    //cin>>_;
    up(i,1,_,1){
        solve();
    }
    return CNZZC;
}
```
