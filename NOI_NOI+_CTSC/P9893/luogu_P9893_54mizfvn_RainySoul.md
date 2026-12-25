这个螳臂题目调了主播 3 个晚上。写一发题解。

首先有一个 $O(n^2)$ 做法，考虑枚举最小组的战斗力 $c$，这只有 $2n$ 种可能。然后强制限制只有 $\sum \ge c$ 的组参与转移后，$dp$ 最大组的最小值。

设计状态 $dp_{i}$ 表示考虑到第 $i$ 个人的最小值，转移并不复杂：

若 $a_i\ge c$，$a_i$ 单独开一组：$dp_i=\max(dp_{i-1},a_i)$。

若 $a_{i}+a_{i-1}\ge c$，$i$ 和 $i-1$ 合并成一组：$dp_{i}=\max(dp_{i-2},a_i+a_{i-1})$。

可以使用 $(\min,\max)$ 矩阵加速转移，矩阵长成这个样子：

$$
\begin{bmatrix}
dp_{i-2}&dp_{i-1}
\end{bmatrix}

\begin{bmatrix}
\inf & a_i+a_{i-1}
\\
-\inf & a_i
\end{bmatrix}
=
\begin{bmatrix}
dp_{i-1} & dp_{i}
\end{bmatrix}
$$

然后初始 $c$ 最小的时候所有转移都是成立的，考虑 $c$ 增大会有一些转移被你设成不合法的，就是将所有 $a_i+a_{i-1}$ 和 $a_i$ 中 $<c$ 的设成 $\inf$。考虑一个矩阵至多发生两次修改，所以暴力修改均摊复杂度正确。总时间复杂度 $O(Tn\log n)$，带 $4$ 倍常数。

代码细节有点点多，比较容易挂的地方：

1. $i=1$ 的转移矩阵没有 $a_i+a_{i-1}$。
2. 答案矩阵的初始值是 $dp_{-1}=\inf,dp_0=-\inf$。
3. 特别检查一下你的修改矩阵部分有没有写错。

售后服务：如果你写的是这个做法调不出来可以@主播帮你调。但你需要确保主播此时还是一个在役选手。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=100010,inf=1e18;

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

int n,a[N];
set<int> s;

struct matrix{
    int M[2][2];
    matrix(){
        for(int i=0;i<=1;i++)
            for(int j=0;j<=1;j++)
                M[i][j]=inf;
    }
}ans;

struct zyx{int now,loc;};
vector<zyx> v;
bool cmp(zyx a,zyx b){return a.now>b.now;}

matrix mul(matrix a,matrix b){
    matrix temp;
    for(int i=0;i<=1;i++)
        for(int k=0;k<=1;k++)
            for(int j=0;j<=1;j++)
                temp.M[i][j]=min(temp.M[i][j],max(a.M[i][k],b.M[k][j]));
    return temp;
}

struct SegementTree{
    matrix w[N<<2];
    void pushup(int u){
        w[u]=mul(w[u*2],w[u*2+1]);
    }
    void build(int u,int l,int r){
        if(l==r){
            w[u].M[0][0]=inf;
            if(l==1)w[u].M[0][1]=-inf;
            else w[u].M[0][1]=a[l]+a[l-1];
            w[u].M[1][0]=-inf;
            w[u].M[1][1]=a[l];
            return;
        }
        int mid=(l+r)>>1;
        build(u*2,l,mid);
        build(u*2+1,mid+1,r);
        pushup(u);
    }
    void update(int u,int l,int r,int x,matrix k){
        if(l==r){
            w[u]=k;
            return;
        }
        int mid=(l+r)>>1;
        if(x<=mid)update(u*2,l,mid,x,k);
        else update(u*2+1,mid+1,r,x,k);
        pushup(u);
    }
}T;

void solve(){
    s.clear();v.clear();
    n=read();
    for(int i=1;i<=n;i++)a[i]=read();
    for(int i=1;i<=n;i++){
        s.insert(a[i]);
        v.push_back((zyx){a[i],i});
        if(i>1){
            s.insert(a[i]+a[i-1]);
            v.push_back((zyx){a[i]+a[i-1],i});
        }
    }
    sort(v.begin(),v.end(),cmp);
    //初始时所有转移都是成立的，然后随着c的增大原本一些成立的转移可能变成不成立了
    T.build(1,1,n);
    int res=inf;
    for(auto c:s){
        while(v.back().now<c){
            zyx t=v.back();
            matrix m;
            m.M[0][0]=inf;
            if(a[t.loc]+a[t.loc-1]>=c)m.M[0][1]=a[t.loc]+a[t.loc-1];
            else m.M[0][1]=inf;
            m.M[1][0]=-inf;
            if(a[t.loc]>=c)m.M[1][1]=a[t.loc];
            else m.M[1][1]=inf;
            T.update(1,1,n,t.loc,m);
            v.pop_back();
        }
        matrix ans;
        ans.M[0][0]=inf,ans.M[0][1]=-inf;
        ans=mul(ans,T.w[1]);
        res=min(res,ans.M[0][1]-c);
    }
    cout<<res<<'\n';
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int T=read();
    while(T--)solve();
    return 0;
}
```
