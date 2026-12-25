这里展现一种比较逆天分治解法。

下文中 $sua_i$ 表示第一行第 $1$ 至 $i$ 列之和。

### Step 1：三行变成一行

题目中的数表出现了三行数。明显地感觉到只有第二行是重要的。但是如何转化呢？

考虑对第二行上的每一个位置算出到达这个位置的答案。例如走到 $(2,i)$ 的答案就是 $dp_i$。只要算出所有的 $dp_i$，答案就是易得的了。不难感觉到这个问题就像带权的区间覆盖问题一样。但是第一行该如何处理呢？

**考虑把第二行平移 $1$ 格**。比如

|  1  |  2  |  3  |  4  |
| :-: | :-: | :-: | :-: |
|  1  |  0  |  2  |  -1 |
|  -3 |  1  |  9  |  2  |
|  3  |  2  |  4  |  1  |

变成

|  1  |  2  |  3  |  4  |  5  |
| :-: | :-: | :-: | :-: | :-: |
|  1  |  0  |  2  |  -1 |     |
|     |  -3 |  1  |  9  |  2  |
|     |  3  |  2  |  4  |  1  |

在计算之前加入对于所有收费的三元组 $(l,r,x)$，加入区间 $[l,r]$，权值为 $x$。在考虑计算 $dp_i$ 时，加入区间 $[1,i-1]$，权值为 $-sua_{i-1}$，此时的 $dp_i$ 就相当于最小权区间覆盖 $[1,i]$。

当然不一定非要这样子思考，但这确实让问题更加模型化了。

这是朴素的暴力：

```cpp
bool FLA;
int n,q;
int a[MAXN],b[MAXN],c[MAXN],sua[MAXN],suc[MAXN],sub[MAXN];
int dp[MAXN];
int L[MAXN],R[MAXN],K[MAXN];
bool FLB;
signed main(){
    cerr<<((&FLB)-(&FLA))/1024.0/1024<<endl;
    cin>>n>>q;
    rep(i,1,n){a[i]=qread();sua[i]=sua[i-1]+a[i];}
    rep(i,1,n)b[i+1]=qread();
    rep(i,1,n+1)sub[i]=sub[i-1]+b[i];
    rep(i,1,n)c[i+1]=qread();
    vep(i,n+1,1)suc[i]=suc[i+1]+c[i];
    rep(i,1,q){
        L[i]=qread(),R[i]=qread()+1,K[i]=qread();
    }
    int ans=-1e18;
    memset(dp,-0x3f,sizeof(dp));
    rep(i,2,n+1){
        chmx(dp[i-1],sua[i-1]);
        rep(j,1,q){
            if(R[j]>=i){
                rep(k,L[j],i-1){
                    chmx(dp[i],dp[k]+sub[i]-sub[k]-K[j]);
                }
            }
        }
        chmx(ans,dp[i]+suc[i]);
    }
    cout<<ans;
}
```

这里的下标比较耐人寻味了，经过一番调整，有式子 $dp_i=V_i+\max_{j=1}^{i-1} (val_j-\min_{L_k\le j\le i\le R_k}K_k)$。其中 $V$ 是常量，$val_j$ 是计算完 $j$ 的答案可以立即得到的。这意味转移限制就是区间 $[L_k,R_k]$ 包含 $[j,i]$。

### Step 2：分治优化

熟悉的这个问题的人可能已经在码线段树了。但是当时忘记了这个解法。于是在苦思冥想之后想到一种逆天的分治方法：

一般的分治是计算 $[l,r]$ 的答案时，考虑 $[l,mid]$ 对 $[mid+1,r]$ 的影响。但是这里有区间，于是也把区间丢到分治的函数里面去。

对于区间 $[L_i,R_i]$，如果其全部都在 $[l,mid]$，显然其只会对左边影响。如果其全部都在 $[mid+1,r]$，显然其只会对右边影响。

那么如果 $L_i\le mid< R_i$ 呢？首先它回去掺和左边对右边的贡献，但是它同时也会影响到左边右边答案的计算。这意味着我们必须把它同时下方到两边。这种操作一般会导致复杂度挂掉。但是我们观察发现，计算 $[l,r]$ 答案时，区间 $[L_i,R_i]$ 只需要关心其与 $[l,r]$ 的交，而且对于交相同的区间，我们只需要取权值最小的一个了。而我们将区间 $[L_i,R_i]$ 擘开为 $[L_i,mid],[mid+1,R_i]$ 时，分别是区间 $[l,mid]$ 的后缀，$[mid+1,r]$ 的前缀。而区间的前缀与后缀都是十分有限的。

具体地说，我们的行为是：一开始分治 $[1,n+1]$ 时，我们携带了所有的区间 $[L_i,R_i]$。分治到 $[l,r]$ 时，先将区间与 $[l,r]$ 取交，去重（这里指去掉左右端点相同而权值更大的区间）。随后对于满足右端点小于等于 $mid$ 的区间直接分到集合 $L$，左端点大于 $mid$ 的直接分到 $R$，其余满足 $L_i\le mid< R_i$ 的区间，把 $[L_i,mid]$ 分给 $L$，$[mid+1,R]$ 分给 $R$。之后 $[l,mid]$ 携带着 $L$ 递归，$[mid+1,r]$ 携带 $R$ 递归。

我们证明所有分治的 $[l,r]$ 携带的区间总数是 $O((n+q) \log _2n)$。对于分治区间 $[l,r]$，考虑既不是其前缀也非其后缀之携带区间，称之为正常区间。显然正常区间必然在父亲时只传递给了一个儿子。于是正常区间总数只有 $O(q \log _2n)$ 个，而其余区间称为反常，至多有 $2(r-l+1)$ 个，综上这些区间只有 $O((n+q) \log _2n)$。$\text{QED}$。

随后考虑如何计算 $[l,mid]$ 对 $[mid+1,r]$ 的贡献，必须依赖于 $L_i\le mid< R_i$ 的媒介区间，具体地，对于 $[l,mid]$ 中的点 $x$，若 $L_i\le x$，其可以对右边的 $mid+1\le y\le R_i$ 贡献 $dp_x-K_i$。

于是只要维护 $[l,mid]$ 的后缀 $\max$。通过枚举媒介区间，可以类似差分计算对 $[mid+1,r]$ 的贡献。

Code：

```cpp
bool FLA;
int n,q;
int a[MAXN],b[MAXN],c[MAXN],sua[MAXN],suc[MAXN],sub[MAXN];
int dp[MAXN];
struct Qu{
    int l,r,x;
    Qu(){l=r=x=inf;}
    Qu(int L,int R,int X):l(L),r(R),x(X){}
    bool operator<(const Qu&b)const{return r==b.r?(l==b.l?x<b.x:l<b.l):r<b.r;}
};
int ans=-1e18;
Qu tmp[MAXN<<2];
int va[MAXN];
void solve(int l,int r,vector<Qu>Q){
    if(l==r){
        dp[l]+=sub[l];
        chmx(ans,dp[l]+suc[l]);
        chmx(dp[l],sua[l]);
        return;
    }mdI;
    rep(i,0,(int)Q.size()-1){chmx(Q[i].l,l);chmi(Q[i].r,r);}
    sort(Q.begin(),Q.end());
    vector<Qu>Q1;if(Q.size())Q1.pbI(Q[0]);
    rep(i,1,(int)Q.size()-1){
        if(Q[i].l==Q[i-1].l&&Q[i].r==Q[i-1].r){continue;}
        Q1.pbI(Q[i]);
    }
    int len1=0,len3=0;
    vector<Qu>Mid,L,R;
    for(auto it:Q1){
        if(it.r<=mid)L.pbI(it);
        else if(it.l>mid)R.pbI(it);
        else{Mid.pbI(it),L.pbI(it),R.pbI(it);}
    }
    solve(l,mid,L);
    rep(i,mid+1,r)va[i]=-inf;
    vep(i,mid,l){va[i]=max(va[i+1],dp[i]-sub[i]);}
    for(auto it:Mid){
        chmx(it.l,l);
        chmi(it.r,r);
        chmx(va[it.r],va[it.l]-it.x);
    }
    vep(i,r,mid+1){
        if(i!=r)chmx(va[i],va[i+1]);
        chmx(dp[i],va[i]);
    }
    solve(mid+1,r,R);
}
bool FLB;
signed main(){
    cerr<<((&FLB)-(&FLA))/1024.0/1024<<endl;
    cin>>n>>q;
    rep(i,1,n){a[i]=qread();sua[i]=sua[i-1]+a[i];}
    rep(i,1,n)b[i+1]=qread();rep(i,1,n+1)sub[i]=sub[i-1]+b[i];
    rep(i,1,n)c[i+1]=qread();vep(i,n+1,1)suc[i]=suc[i+1]+c[i];
    vector<Qu>Q;
    rep(i,1,q){Qu a;a.l=qread();a.r=qread()+1;a.x=qread();Q.pbI(a);}
    memset(dp,-0x3f,sizeof(dp));
    solve(1,n+1,Q);
    cout<<ans;
}
```

这样做无疑是有代价的，需要用 $\text{vector}$ 存储携带的区间。但是跑得依旧很快。甚至我这里去重直接写的是排序去重，再精细一点可以做单 $\log$。
