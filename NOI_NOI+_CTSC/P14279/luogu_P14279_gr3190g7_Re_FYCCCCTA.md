[P14279 [ROI 2014 Day2] 乌拉尔高速公路](https://www.luogu.com.cn/problem/P14279)

900 AC！

---

一个自然的想法是将每个岩层看作一个点，用一个有向边表示某个点深度大于另一个点，然后拓扑排序。建图方式是简单的：从后往前将每个钻井穿过的岩层连上边，再新建一个代表钻井的点连向最后一个岩层。然后对于每个岩层再向在这个区间内且未穿过此岩层的钻井所代表的点连边。样例的图画出来是这样的：

![](https://cdn.luogu.com.cn/upload/image_hosting/jf3e476f.png)

其中上面的点代表岩层，下面的代表钻井。

但这样建图会炸。很明显岩层连向的钻井是一个区间，因此采用线段树优化建图，建图时枚举每个穿过当前岩层的钻井，它们将整个钻井区间划分成了若干块，每块分别连边即可。时间复杂度 $O(\sum k \log n)$，因为题目保证 $\sum k \le 10^6$ 因此可以通过。

---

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
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mid ((l+r)>>1)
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
{cout<<(#a)<<": ";\
FOR(iiii,be,ed)cout<<'['<<iiii<<"]="<<a[iiii]<<(iiii<ed?", ":"\n");}
const int N=1e5+5;
struct Seg{int l,r;}a[N];
int n,m,x[N],pos[N],ind[N*5];
vector<int> e[N*5],p[N];
void addEdge(int u,int v){e[u].psbk(v); ++ind[v];}
int id(int y){return (m<<2)+y;}
void build(int p,int l,int r){
    if(l==r) return pos[l]=p,void(0);
    addEdge(p,ls(p)),addEdge(p,rs(p));
    build(ls(p),l,mid); 
    build(rs(p),mid+1,r);
}
void update(int p,int l,int r,int x,int y,int k){
    if(x<=l&&r<=y) return addEdge(k,p),void(0);
    if(x<=mid) update(ls(p),l,mid,x,y,k);
    if(y>mid) update(rs(p),mid+1,r,x,y,k);
}
signed main(){
    CLOSE_TIE
    cin>>n;
    FOR(i,1,n) cin>>a[i].l>>a[i].r;
    cin>>m;
    build(1,1,m);
    FOR(i,1,m){
        int k;
        cin>>x[i]>>k;
        int lst=0;
        FOR(j,1,k){
            int s; cin>>s;
            p[s].psbk(i);
            if(lst) addEdge(id(s),id(lst));
            lst=s;
        }
        addEdge(pos[i],id(lst));
    }
    FOR(i,1,n){
        int L=lower_bound(x+1,x+m+1,a[i].l)-x,R=upper_bound(x+1,x+m+1,a[i].r)-x-1;
        int lst=L;
        for(int j:p[i]){
            if(lst<=j-1) update(1,1,m,lst,j-1,id(i));
            lst=j+1;
        }
        if(lst<=R) update(1,1,m,lst,R,id(i));
    }
    queue<int> q;
    vector<int> ans;
    FOR(i,1,(m<<2)+n)
        if(!ind[i]) q.push(i);
    while(!q.empty()){
        int u=q.front(); q.pop();
        if(u>(m<<2)) ans.psbk(u-(m<<2));
        for(int v:e[u])
            if(!(--ind[v])) q.push(v);
    }
    reverse(ans.begin(),ans.end());
    for(int i:ans) cout<<i<<' ';
    return 0;
}
```
::::
