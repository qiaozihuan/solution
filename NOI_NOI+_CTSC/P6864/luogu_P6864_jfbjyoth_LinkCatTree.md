本篇博客介绍了题解区较主流的矩阵 + 线段树的做法，希望能够给你帮助。

一些更好的观感：[View in 3ZincBlog](https://3zinc.github.io/2023/58502/)。

## 1. 操作一

对于操作一，很明显，它会增加到上一个操作二为止的所有操作数（包括它本身）。

举个例子：对于字符串 $\texttt{(()())()}$，如果执行操作一，会多出 $3$ 的合法的括号序列。这三个合法的括号序列分别是：$\texttt{(()())()()}$，$\texttt{()()}$ 和 $\texttt{()}$。

由此，我们可以得出操作一时，矩阵的转移。

$t_1=\begin{bmatrix}1&0&0\\1&1&0\\1&1&1\end{bmatrix}$

在这里，我们用 $a_{1,1}$ 存储常量 $1$（在加一时需要用到），$a_{2,1}$ 表示从上一个操作二到目前为止的所有操作一的数量（**包括当前操作**），而 $a_{3,1}$ 表示目前所有合法括号序列的数量。

（由于在转移时，要加上最近一个操作二，所以 $t_{1,3,1}$ 是 $1$ 而不是 $0$）

## 2. 操作二

由于每个操作二会让答案加 $1$，并使 $a_{2,1}$ 变为 $0$。可得矩阵 $t_2$。

$t_2=\begin{bmatrix}1&0&0\\0&0&0\\1&1&1\end{bmatrix}$

## 3. 操作三

考虑操作三，相当于把矩阵更改之前某个状态的矩阵，也就是把这个操作对应的矩阵翻转并相乘，因为矩阵乘法有结合律，可以使用线段树维护。

## 4. 实现

在最后输出答案的时候，需要再乘上一个 $\begin{bmatrix}1&1&1\end{bmatrix}$，表示初始状态。

代码丑陋，仅供参考：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAXN=200005;
int n,op[MAXN],x[MAXN];
bool cancel[MAXN];
struct Matrix {
    ll a[3][3];
    Matrix() {
        memset(a,0,sizeof(a));
        return ;
    }
    friend Matrix operator*(const Matrix tmp1,const Matrix tmp2) {
        Matrix res;
        for(int i=0;i<3;i++) for(int j=0;j<3;j++) for(int k=0;k<3;k++)
            res.a[i][k]+=tmp1.a[i][j]*tmp2.a[j][k];
        return res;
    }
};
Matrix tree[MAXN<<2],mat[4],tmp;
void change(int l,int r,int p,int x,int i) {
    if(l==r) {
        tree[p]=mat[i];
        return ;
    }
    int mid=l+r>>1;
    if(x<=mid) change(l,mid,p<<1,x,i);
    if(x>mid) change(mid+1,r,p<<1|1,x,i);
    tree[p]=tree[p<<1]*tree[p<<1|1];
    return ;
}
int main() {
    scanf("%d",&n);
    mat[1].a[0][0]=mat[1].a[1][0]=mat[1].a[1][1]=mat[1].a[2][0]=mat[1].a[2][1]=mat[1].a[2][2]=1LL;
    mat[2].a[0][0]=mat[2].a[2][0]=mat[2].a[2][1]=mat[2].a[2][2]=1LL;
    mat[3].a[0][0]=mat[3].a[1][1]=mat[3].a[2][2]=1LL;
    tmp.a[0][0]=tmp.a[0][1]=tmp.a[0][2]=1;
    for(int i=1;i<=(n<<2);i++) tree[i]=mat[3];
    for(int i=1;i<=n;i++) {
        scanf("%d",&op[i]);
        if(op[i]<=2) change(1,n,1,i,op[i]);
        else {
            scanf("%d",&x[i]);
            if(op[x[i]]==3) x[i]=x[x[i]];
            if(cancel[x[i]]) change(1,n,1,x[i],op[x[i]]);
            else change(1,n,1,x[i],3);
            cancel[x[i]]=!cancel[x[i]];
        }
        printf("%lld\n",(tmp*tree[1]).a[0][0]);
    }
    system("pause");
    return 0;
}
```
