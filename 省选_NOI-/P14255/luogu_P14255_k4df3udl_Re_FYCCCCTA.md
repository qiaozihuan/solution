[P14255 列车（train）](https://www.luogu.com.cn/problem/P14255)

呜呜呜气死我了比赛时全想 T2 了结果还没想出来，T3 距离正解就差一步。

---

不难发现无论如何修改，以同一个城市为起点站的列车的所有终点站的编号总是是一段连续的区间，我们设 $be_i$ 表示以城市 $i$ 为起点站的列车中，终点站编号最小的列车的终点站编号，则以城市 $i$ 为起点的列车的终点站编号组成的区间为 $[be_i,n]$。

根据此可以得到一个稍微优秀一点的暴力做法：

- 修改操作可看作 $\forall i \in [x,y-1], be_i \leftarrow \max(be_i,y+1)$。

- 查询操作可看作 $\min_{i \in [1,x] \wedge be_i \le n} p_{\max(y,be_i)}-p_i$。简单解释一下：首先因为要从城市 $x$ 出发，所以列车的起点站 $i$ 必须满足 $i \in [1,x]$。其次要保证存在起点站为 $i$ 的列车，即 $be_i \le n$。此时因为 $p$ 单调递增，则如果 $y \ge be_i$，花费为 $p_y-p_i$；否则又因为一趟车会停靠所有经过的城市，因此花费为 $p_{be_i}-p_i$，两者合起来也就是 $p_{\max(y,be_i)}-p_i$。

于是我们就有了一个 $O(Tnm)$ 的做法，期望得分 $28$，核心代码如下：

```cpp
void solve(){
    cin>>n>>m;
    FOR(i,1,n) cin>>p[i];
    FOR(i,1,n) be[i]=i+1;
    while(m--){
        int op,x,y;
        cin>>op>>x>>y;
        if(op==1){
            FOR(i,x,y-1) be[i]=max(be[i],y+1);
        }else{
            int ans=INF;
            FOR(i,1,x)
                if(be[i]<=n&&p[max(y,be[i])]-p[i]<ans)
                    ans=p[max(y,be[i])]-p[i];
            if(ans==INF) cout<<-1<<endl;
            else cout<<ans<<endl;
        }
    }
}
```

考虑优化。一般人看到区间取 $\max$ 就会想到吉司机线段树，这题应该也可以。另一种方式是注意到 $be$ 是单调不降的，根据此来优化。

对于后者，具体来说，我们用线段树维护 $be$，则：

- 对于修改操作，我们将 $\max(be_i,y+1)$ 拆开，看作前一部分不修改，后一部分区间赋值，这样就转换为了区间赋值操作。具体来说，先线段树上二分找到第一个满足 $be_{pos}>y+1$ 的 $pos$，如果 $x<pos$，则 $\forall i \in[x,\min(pos-1,y-1)],be_i \leftarrow y+1$，否则不操作。

- 对于查询操作，依旧将 $\max(y,be_i)$ 拆开，则答案可看作 $p_{be_i}-p_i$ 和 $p_y-p_i$ 两种取 $\min$。具体来说，先线段树上二分找到第一个满足 $be_{pos}>y$ 的 $pos$。如果 $pos>x$，则说明 $be_x\le y$，因此此时答案一定为 $p_y-p_x$。否则 $\forall i \in [pos,x]$，需要计算 $p_{be_i}-p_i$ 的最小值，于是我们在线段树中再维护一下 $p_{be_i}-p_i$ 的区间最小值；$\forall i \in [1,pos-1]$，需要计算 $p_y-p_i$ 的最小值，因为 $p$ 单调递增，因此最小值即为 $p_y-p_{pos-1}$，注意这里需要满足 $pos>1$。

还有一些小细节：

- $be_n$ 不存在，因此线段树只需要维护 $be_i \sim be_{n-1}$ 。

- 如果修改操作中 $y=n$，则应将对应的区间的 $p_{be_i}-p_i$ 的最小值设为 $\inf$。

- 多测记得清空！

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define FOR(i,a,b) for(int i=(a),E##i=(b);i<=E##i;i++)
#define REV(i,a,b) for(int i=(a),E##i=(b);i>=E##i;i--)
#define CLOSE_TIE ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define psbk push_back
#define mkp make_pair
#define endl '\n'
template <typename T>
void _outval(string s,int p,const T &t) {cout<<s.substr(p,s.length()-p)<<'='<<t<<endl; }
template <typename T, typename... Args>
void _outval(string s,int p,const T &t,const Args &...rest){
    string n="";
    while(s[p]!=',') n+=s[p++];
    cout<<n<<'='<<t<<", ";
    _outval(s,p+1,rest...);
}
#define outval(...) _outval(#__VA_ARGS__,0,__VA_ARGS__)
#define outarr(a,be,ed)\
cout<<(#a)<<": ";\
FOR(iiii,be,ed)cout<<'['<<iiii<<"]="<<a[iiii]<<(iiii<ed?", ":"\n");
const int N=1e5+5;
const int INF=1e9+5;
int T,n,m,a[N],be[N];
struct SegTree{
    //维护 max(be[i]),min(a[be[i]]-a[i])
    int mx[N<<2],mn[N<<2],tag[N<<2];
    #define ls(p) (p<<1)
    #define rs(p) (p<<1|1)
    #define mid ((l+r)>>1)
    void push_up(int p){
        mx[p]=max(mx[ls(p)],mx[rs(p)]);
        mn[p]=min(mn[ls(p)],mn[rs(p)]);
    }
    void build(int p,int l,int r){
        mn[p]=INF; mx[p]=tag[p]=0;
        if(l==r) return mx[p]=l+1,mn[p]=a[l+1]-a[l],void(0);
        build(ls(p),l,mid);
        build(rs(p),mid+1,r);
        push_up(p);
    }
    void add_tag(int p,int l,int r,int d){
        mx[p]=tag[p]=d;
        mn[p]=(d>n?INF:a[d]-a[r]);
    }
    void push_down(int p,int l,int r){
        if(tag[p]){
            add_tag(ls(p),l,mid,tag[p]);
            add_tag(rs(p),mid+1,r,tag[p]);
            tag[p]=0;
        }
    }
    void update(int p,int l,int r,int x,int y,int k){
        if(x<=l&&r<=y) return add_tag(p,l,r,k),void(0);
        push_down(p,l,r);
        if(x<=mid) update(ls(p),l,mid,x,y,k);
        if(y>mid) update(rs(p),mid+1,r,x,y,k);
        push_up(p);
    }
    int binary(int p,int l,int r,int k){//第一个大于k的数字
        if(l==r) return (mx[p]<=k?n:l);
        push_down(p,l,r);
        if(mx[ls(p)]<=k) return binary(rs(p),mid+1,r,k);
        else return binary(ls(p),l,mid,k);
    }
    int query(int p,int l,int r,int x,int y){
        if(x<=l&&r<=y) return mn[p];
        push_down(p,l,r);
        int ans=INF;
        if(x<=mid) ans=min(ans,query(ls(p),l,mid,x,y));
        if(y>mid) ans=min(ans,query(rs(p),mid+1,r,x,y));
        return ans;
    }
}t;//维护 be
void solve(){
    cin>>n>>m;
    FOR(i,1,n) cin>>a[i];
    t.build(1,1,n-1);
    while(m--){
        int op,x,y;
        cin>>op>>x>>y;
        if(op==1){
            int pos=t.binary(1,1,n-1,y+1);
            if(x<pos) t.update(1,1,n-1,x,min(pos-1,y-1),y+1);
        }
        else{
            int pos=t.binary(1,1,n-1,y),ans=INF;
            if(pos<=x){
                ans=min(ans,t.query(1,1,n-1,pos,x));
                if(pos>1) ans=min(ans,a[y]-a[pos-1]);
            }
            else ans=a[y]-a[x];
            cout<<(ans==INF?-1:ans)<<endl;
        }

    }
}
signed main(){
    CLOSE_TIE
    cin>>T;
    while(T--) solve();
    return 0;
}
```
::::
