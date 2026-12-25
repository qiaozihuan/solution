线段树维护抽象矩阵乘法好题。

首先容易观察到一个性质：可以构造出一种最优方案，使得每个区间单调。

证明很简单，考虑一个单峰区间，你从峰上给它切开，答案一定不会更差。

令 $d_i=a_i-a_{i-1}$，则我们需要的区间划分就是使得 $[l,r]$ 中的 $d_{l+1},\dots,d_r$ 同号。

设 $f_{i,0/1}$ 表示以$i$ 结尾，最后一段是递增 or 递减段，已经考虑部分的最大权值和。转移很容易得出：

$$
f_{i,0}=\max(f_{i-1,0}+[d_i\ge 0]\cdot\left|d_i\right|,f_{i-1,1})\\
f_{i,1}=\max(f_{i-1,1}+[d_i\le 0]\cdot\left|d_i\right|,f_{i-1,0})\\
$$
然后就可以使用抽象矩阵乘法来维护了！具体的，维护一个 $(\max,+)$ 矩阵乘法：
$$
\begin{bmatrix}
f_{i,0}\\
f_{i,1}
\end{bmatrix}
=
\begin{bmatrix}
[d_i\ge 0]\cdot\left|d_i\right|&0\\
0& [d_i\le 0]\cdot\left|d_i\right|
\end{bmatrix}
\cdot
\begin{bmatrix}
f_{i-1,0}\\
f_{i-1,1}
\end{bmatrix}
$$
区间加变成两次单点修改，然后使用线段树维护抽象矩阵乘法就做完了。

细节见代码。

Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const ll inf=(1ll)<<50;
int n,q;
ll a[500050],d[500050];
struct martix{
    ll a[2][2];
    void clear(){memset(a,0,sizeof a);}
    void I(){for(int i=0;i<2;i++)a[i][i]=1;}
    martix(){clear();}
};
martix operator*(martix a,martix b){
    martix c;
    for(int i=0;i<2;i++)for(int j=0;j<2;j++)c.a[i][j]=-inf;
    for(int i=0;i<2;i++)
        for(int j=0;j<2;j++)
            for(int k=0;k<2;k++)
                c.a[i][j]=max(c.a[i][j],a.a[i][k]+b.a[k][j]);
    return c;
}
#define ls p<<1
#define rs p<<1|1
martix s[500050<<2];
void pushup(int p){
    s[p]=s[ls]*s[rs];
}
void build(int p,int l,int r){
    if(l==r){
        s[p].a[0][0]=(d[l]>=0)*abs(d[l]),s[p].a[0][1]=0;
        s[p].a[1][0]=0,s[p].a[1][1]=(d[l]<=0)*abs(d[l]);
        return;
    }
    int mid=(l+r)>>1;
    build(ls,l,mid);
    build(rs,mid+1,r);
    pushup(p);
}
void change(int p,int l,int r,int k,ll v){
    if(l==r&&l==k){
        d[k]+=v;
        s[p].a[0][0]=(d[l]>=0)*abs(d[l]),s[p].a[0][1]=0;
        s[p].a[1][0]=0,s[p].a[1][1]=(d[l]<=0)*abs(d[l]);
        return;
    }
    int mid=(l+r)>>1;
    if(k<=mid)change(ls,l,mid,k,v);
    else change(rs,mid+1,r,k,v);
    pushup(p);
}
martix query(int p,int l,int r,int L,int R){
    if(L<=l&&r<=R)return s[p];
    int mid=(l+r)>>1;
    if(L>mid)return query(rs,mid+1,r,L,R);
    if(R<=mid)return query(ls,l,mid,L,R);
    return query(ls,l,mid,L,R)*query(rs,mid+1,r,L,R);
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    martix S;
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=2;i<=n;i++)d[i]=a[i]-a[i-1];
    build(1,1,n);
    while(q--){
        int l,r,x;
        cin>>l>>r>>x;
        if(l>1)change(1,1,n,l,x);
        if(r<n)change(1,1,n,r+1,-x);
        S=query(1,1,n,1,n);
        cout<<max({S.a[0][0],S.a[0][1],S.a[1][0],S.a[1][1]})<<endl;
    }
    return 0;
}
```
