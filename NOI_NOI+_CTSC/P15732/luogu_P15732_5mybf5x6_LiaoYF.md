## 做法

首先直接考虑叶子怎么填并不是很好考虑。所以从根开始看，转化到子节点里面的子问题。

对于每个节点 $p$，设 $f_p(x)$ 表示这个点填 $x$ 能得到的最小花费。那么它就是两边做一个 $(\min,+)$ 卷积，然后再加上它自己的贡献。也就是：

$$
f_p(x)=\min_y (f_{2p}(y)+f_{2p+1}(x-y))+|x-A_p|
$$

先考虑一下叶子的合并会发生什么。看到是个 $(\min,+)$ 卷积，发现它叶子的函数是凸的，所以做 $(\min,+)$ 卷积之后还是凸的。也就是说这个 $(\min,+)$ 卷积是个闵可夫斯基和。打表发现它做这个 $(\min,+)$ 卷积之后变成了 $|x-(A_1+A_2)|$，原因在下面解释。再加上 $|x-A_p|$ 之后就变成了一个 $|x-a|+|x-b|$ 的形式。

总之，对于更高的层，也有类似的结论：首先 $f(x)$ 一定可以表示成 $\sum_i |x-c_i|$。证明的话考虑闵可夫斯基和的过程，归纳证明：它两边的斜率数组是完全一样的，所以合并出来的斜率不变，斜率不变就一定还能用相同个数的绝对值函数相加表示，然后 $c_i$ 变成了两边的 $c$ 的对位加。

注意：做 $(\min,+)$ 卷积是不改变 $c$ 的长度的，只有最后额外放入的 $p$ 自己的那个 $|x-A_p|$ 才会让 $c$ 的长度增加 $1$。所以这个 $c$ 的长度是子树树高。

那么直接暴力合并就行了。每次修改要做 $\log$ 次合并。每次合并两边做了对位加之后要排序，但是它是对一个长度为 $\log$ 的数组排序，可以通过。

求出来 $c$ 之后怎么算答案：这个 $\sum_i |x-c_i|$ 可以看成数轴上有一些点 $c_i$，要选一个点到它们的距离和最小。很明显选中间一段。这样前一半的 $c$ 贡献 $-1$，后一半的 $c$ 贡献 $1$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define ull unsigned long long
#define pii pair<ll,ll>
#define fi first
#define se second
#define i128 __int128
#define ALL(x) x.begin(),x.end()
#define file(x) freopen(x".in","r",stdin),freopen(x".out","w",stdout)
#ifdef LOCAL
#include "debug.h"
#else
#define debug(...) 42
#endif
using namespace std;
const ll INF=1e18;
const int N=2000005;
const int MOD1=1e9+7,MOD2=998244353;
const int MOD=MOD1;
int n,q;
int a[N];
vector<int> vec[N];
vector<int> merge_(vector<int> x,vector<int> y,int nx){
    vector<int> res;
    for(int i=0;i<x.size();i++){
        res.push_back(x[i]+y[i]);
    }
    res.push_back(nx);
    sort(ALL(res));
    return res;
}
void build(int p){
    if(p>=(1<<n)){
        vec[p].clear();
        return;
    }
    build(p*2);
    build(p*2+1);
    vec[p]=merge_(vec[p*2],vec[p*2+1],a[p]);
}
int query(){
    int mid=(vec[1].size()-1)/2;
    int res=0;
    if(vec[1].size()%2==0){
        for(int i=0;i<=mid;i++){
            res-=vec[1][i];
        }
        for(int i=mid+1;i<vec[1].size();i++){
            res+=vec[1][i];
        }
    }else{
        for(int i=0;i<mid;i++){
            res-=vec[1][i];
        }
        for(int i=mid+1;i<vec[1].size();i++){
            res+=vec[1][i];
        }
    }
    return res;
}
void modify(int p,int c){
    int now=p;
    a[p]=c;
    while(now){
        vec[now]=merge_(vec[now*2],vec[now*2+1],a[now]);
        now/=2;
    }
}
void solve_(){
    cin>>n;
    for(int i=1;i<(1<<n);i++){
        cin>>a[i];
        vec[i].clear();
    }
    build(1);
    cin>>q;
    while(q--){
        int x,y;
        cin>>x>>y;
        modify(x,y);
        cout<<query()<<"\n";
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int cid,testcase,multitest=0;
    if(multitest)cin>>cid>>testcase;
    else testcase=1;
    while(testcase--){
        solve_();
    }
    return 0;
}
```
