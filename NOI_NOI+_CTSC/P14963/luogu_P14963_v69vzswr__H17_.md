## 前言

学习了一点好玩的东西，看起来扩展起来非常有用。

## 题目分析

容易发现何意味可以转化为对两个序列分别消消乐。

于是变为带修问两个序列消消乐值是否相等。我们需要的就是找一个消消乐值来刻画消消乐。

这里消消乐值和普通维护两个序列是否相等的哈希值作用一样，都是判定是否符合条件，只是这个题条件是消消乐之后相等。

我们考虑消消乐本身是个啥：把元素往栈里面扔，如果栈顶相同就消了。为了方便我们把这个“消了”的操作当做逆元，就可以直接运算了。

也就是我们需要一个东西，这个东西具有结合律，这个东西逆元是自己。

当然由于 $\{a,b,a,b\}$ 这样的序列不能消，所以不能有交换律。

其实经过发现，我们可以构造一个矩阵：$\begin{bmatrix}a & \frac{1-a^2}{b}\\
b & -a
\end{bmatrix}$，容易发现这个矩阵的平方是单位矩阵。同时矩阵具有结合律不具有交换律。

同时如果有一个另外的题要求交换律，可以尝试异或 Hash，不过不适用这个题（至少这个直接维护的做法）。

于是线段树维护矩阵乘积就行，一开始初始化好每个值对应的矩阵 $a,b$ 可以随便选（不重复就行）。

时间复杂度可以做到 $O((n+q\log n)\times 2^{\omega})$。

## 代码

矩阵乘法需要循环展开卡常。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5e5+1,p=1e9+7;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
uniform_int_distribution<int>rnd(1,p-2);
int n,q,a[N][2],rt[2],tot;
int qpow(int a,int b){
    int ret=1;
    a%=p;
    while(b){
        if(b&1)
            (ret*=a)%=p;
        (a*=a)%=p,b>>=1;
    }
    return ret;
}
int inv(int x){
    return qpow(x,p-2);
}
struct Matrix{
    int m[2][2];
    int*operator[](int x){
        return m[x];
    }
    Matrix(){
        m[0][0]=m[0][1]=m[1][0]=m[1][1]=0;
    }
    Matrix(int a,int b){
        m[0][0]=a,m[1][0]=b,m[0][1]=(p+((1-a*a)%p))*inv(b)%p,m[1][1]=p-a;
    }
    void I(){
        m[0][0]=m[1][1]=1,m[0][1]=m[1][0]=0;
        return;
    }
    friend bool operator==(Matrix a,Matrix b){
        return a[0][0]==b[0][0]&&a[0][1]==b[0][1]&&a[1][0]==b[1][0]&&a[1][1]==b[1][1];
    }
    friend Matrix operator*(Matrix a,Matrix b){
		Matrix c;
		(c[0][0]=(a[0][0]*b[0][0]+a[0][1]*b[1][0]))%=p;
		(c[0][1]=(a[0][0]*b[0][1]+a[0][1]*b[1][1]))%=p;
		(c[1][0]=(a[1][0]*b[0][0]+a[1][1]*b[1][0]))%=p;
		(c[1][1]=(a[1][0]*b[0][1]+a[1][1]*b[1][1]))%=p;
        return c;
    }
    Matrix&operator*=(Matrix a){
        (*this)=(*this)*a;
        return*this;
    }
}mt[N];
struct SegmentTreeNode{
    int l,r,ls,rs;
    Matrix val;
    SegmentTreeNode(int l=0,int r=0):l(l),r(r),ls(0),rs(0){}
}f[N<<2];
void pushup(int cur){
    f[cur].val=f[f[cur].ls].val*f[f[cur].rs].val;
    return;
}
void build(int l,int r,int h,int&cur){
    f[cur=(++tot)]=SegmentTreeNode(l,r);
    if(l==r){
        f[cur].val=mt[a[l][h]];
        return;
    }
    int mid=midpoint(l,r);
    build(l,mid,h,f[cur].ls),build(mid+1,r,h,f[cur].rs);
    return pushup(cur);
}
void modify(int p,int val,int cur){
    if(f[cur].l==f[cur].r){
        f[cur].val=mt[val];
        return;
    }
    int mid=midpoint(f[cur].l,f[cur].r);
    if(p<=mid)
        modify(p,val,f[cur].ls);
    else
        modify(p,val,f[cur].rs);
    return pushup(cur);
}
Matrix query(int l,int r,int cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return f[cur].val;
    int mid=midpoint(f[cur].l,f[cur].r);
    Matrix res;
    res.I();
    if(l<=mid)
        res*=query(l,r,f[cur].ls);
    if(mid<r)
        res*=query(l,r,f[cur].rs);
    return res;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    for(int i=0;i<N;i++)
        mt[i]=Matrix(rnd(rng),rnd(rng));
    cin>>n>>q;
    for(int i=1;i<=n;i++)
        cin>>a[i][0];
    for(int i=1;i<=n;i++)
        cin>>a[i][1];
    build(1,n,0,rt[0]),build(1,n,1,rt[1]);
    for(int o,l1,r1,l2,r2,p,x;q;--q){
        cin>>o;
        if(o==1){
            cin>>l1>>r1>>l2>>r2;
            cout<<(query(l1,r1,rt[0])==query(l2,r2,rt[1])?"Yes\n":"No\n");
        }
        else{
            cin>>p>>x;
            modify(p,x,rt[o-2]);
        }
    }
    return 0;
}
```
