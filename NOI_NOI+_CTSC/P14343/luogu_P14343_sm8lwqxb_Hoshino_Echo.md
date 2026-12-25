连想带写带调 1h。

我们考虑首先刻画一下一个数对 $(i,j)$ 满足条件可达，不考虑高度。我们只考虑 $i<j$。不难发现这等价于以下两个条件同时满足：

+ $i+a_i \le j \le i+b_i$。
+ $j-b_i \le i \le j-a_i$。

看到这种东西我们考虑直接上扫描线，在 $i+a_i$ 处加入 $i$，在 $i+b_i+1$ 处扣掉 $i$，然后对于一个 $j$ 你查 $[j-b_i,j-a_i]$ 即可。然后我们考虑推广这个做法。显然通过这个你发现如果只要查某个信号塔的答案，我们可以直接在把 $h_i$ 丢进去的时候保留最大值最小值，查询的时候把自己的 $h_i$ 丢进去求答案就好了。推广一下，这是不是等价于对 $[j-b_i,j-a_i]$ 打上了一个 $h_i$ 的历史。我们只需要扫描线的时候求最大值就好了。然后你手玩一下会发现只需要保留答案，区间最大最小，懒标记最大最小就可以轻松合并了，常数也不大。时间复杂度 $O(n \log n)$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
const int N=2e5+5;
ll ooo=1e13;
int h[N],oo=1e9+1,a[N],b[N];ll res[N];
vector<int>c[N],e[N];
vector<pair<int,int> >d[N];
struct Segment{
    ll mx[N<<2],mn[N<<2],mxl[N<<2],mnl[N<<2],ans[N<<2];
    void pushup(int w){
        mn[w]=min(mn[w*2],mn[w*2+1]);
        mx[w]=max(mx[w*2],mx[w*2+1]);
        ans[w]=max(ans[w*2],ans[w*2+1]);
    }
    void amx(int w,ll x){
        ans[w]=max(ans[w],x-mn[w]);
        mxl[w]=max(mxl[w],x);
    }
    void amn(int w,ll x){
        ans[w]=max(ans[w],mx[w]-x);
        mnl[w]=min(mnl[w],x);
    }
    void build(int w,int l,int r){
        ans[w]=-oo;mxl[w]=-oo;mnl[w]=oo;mx[w]=-ooo;mn[w]=ooo;
        if (l==r) return;
        int mid=(l+r)/2;
        build(w*2,l,mid);
        build(w*2+1,mid+1,r);
    }
    void pushdown(int w){
        if (mxl[w]!=-oo){
            amx(w*2,mxl[w]);
            amx(w*2+1,mxl[w]);
            mxl[w]=-oo;
        }
        if (mnl[w]!=oo){
            amn(w*2,mnl[w]);
            amn(w*2+1,mnl[w]);
            mnl[w]=oo;
        }
    }
    void update(int w,int L,int R,int l,int r,ll x){
        if (l>r) return;
        if (L>=l&&R<=r){amx(w,x);amn(w,x);return;}
        pushdown(w);
        int mid=(L+R)/2;
        if (l<=mid) update(w*2,L,mid,l,r,x);
        if (mid<r) update(w*2+1,mid+1,R,l,r,x);
        pushup(w);
    }
    void upd(int w,int L,int R,int l,ll x){
        if (L==R){mx[w]=mn[w]=x;return;}
        pushdown(w);
        int mid=(L+R)/2;
        if (l<=mid) upd(w*2,L,mid,l,x);
        else upd(w*2+1,mid+1,R,l,x);
        pushup(w);
    }
    void updt(int w,int L,int R,int l){
        if (L==R){mx[w]=-ooo;mn[w]=ooo;return;}
        pushdown(w);
        int mid=(L+R)/2;
        if (l<=mid) updt(w*2,L,mid,l);
        else updt(w*2+1,mid+1,R,l);
        pushup(w);
    }
    ll query(int w,int L,int R,int l,int r){
        if (l>r) return -ooo;
        if (L>=l&&R<=r) return ans[w];
        pushdown(w);
        ll ans=-ooo,mid=(L+R)/2;
        if (l<=mid) ans=max(ans,query(w*2,L,mid,l,r));
        if (mid<r) ans=max(ans,query(w*2+1,mid+1,R,l,r));
        return ans;
    }
}Seg;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int n,q;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>h[i]>>a[i]>>b[i];
    Seg.build(1,1,n);
    cin>>q;
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r;
        d[r].push_back({l,i});
    }
    for(int i=1;i<=n;i++){
        if (i+a[i]<=n) c[i+a[i]].push_back(i);
        if (i+b[i]+1<=n) e[i+b[i]+1].push_back(i);
        for(int j=0;j<c[i].size();j++)Seg.upd(1,1,n,c[i][j],h[c[i][j]]);
        for(int j=0;j<e[i].size();j++) Seg.updt(1,1,n,e[i][j]);
        if (i-a[i]>0)Seg.update(1,1,n,i-b[i],i-a[i],h[i]);
        for(int j=0;j<d[i].size();j++) res[d[i][j].second]=Seg.query(1,1,n,d[i][j].first,i);
    }
    for(int i=1;i<=q;i++) if(res[i]<0) cout<<"-1\n";else cout<<res[i]<<"\n";
    return 0;
}
```
