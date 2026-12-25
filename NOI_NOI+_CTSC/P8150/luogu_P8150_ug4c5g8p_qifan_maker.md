考察区间查询 $f(l,r-1)$ 扩展到 $f(l,r)$ 能得到的信息

$$
\begin{aligned}
&f(l,r)-f(l,r-1)\\
={}&\sum_{i=l}^r a_i-\min_{i=l}^r a_i-\sum_{i=l}^{r-1} a_i-\min_{i=l}^{r-1} a_i\\
={}&a_r-\min_{i=l}^{r} a_i+\min_{i=l}^{r-1} a_i
\end{aligned}
$$

分讨一下 $a_r\ge \min_{i=1}^{r-1} a_i$ 和 $a_r< \min_{i=1}^{r-1} a_i$，发现等价于

$$\max\{a_r,\min_{i=l}^{r-1} a_i\}$$

因此只要 $\min_{i=l}^{r-1}a_i\le a_r$ 就可以得到 $a_r$ 的值，进一步地，只要找到全局最小值就可以得到整个排列。

如何找全局最小值？令 $X_i=\max\{a_i,\min_{j=1}^{i-1}a_j\},Y_i=\max\{a_i,\min_{j=i+1}^{n}a_j\}$。

朴素地操作是查询出 $X,Y$，对于非最小值元素 $a_i$ 有 $\min\{X_i,Y_i\}=a_i$，而最小值元素会取到次小值，题目保证元素不相同，用操作 2 查询相同元素即可，代价为 $2n$。

发现大量操作浪费了，没有跨过全局最小值地查询是不必要的，如何优化？类似于 perm，维护双指针 $l,r$ 表示全局最小值在 $[l,r]$ 区间内部，每次查询 $X_r$ 和 $Y_l$：

- $Y_l<X_r$，$a_r\ge \min_{i=l}^{r-1}a_i\ge a_l\land a_l\not=a_r$，因此 $a_r$ 不是全局最小值，$a_r\leftarrow X_r,r\leftarrow r-1$。
- $Y_l>X_r$，同理 $a_l\leftarrow Y_l,l\leftarrow l+1$。
- $Y_l=X_r$，$a_l$ 和 $a_r$ 中有一个是全局最小值，考虑反证：若全局最小值在 $[l+1,r-1]$，则 $Y_l=a_l,X_r=a_r$，$a_l=a_r$ 不成立，故全局最小值不在 $[l+1,r-1]$ 中。用操作 2 对 $a_l$ 和 $a_r$ 问一次即可。

找到全局最小值后把剩下的扫一遍即可。询问次数 $n-1+2=n+1$。可以轻松通过。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned int ui;
typedef long long ll;
typedef unsigned long long ull;
const int N=1000100;
int n;
ull L[N],R[N],X[N],Y[N];
ull query(int l, int r);
ui get(int x);
ull qryL(int k){
    if (k>=n) return 0;
    if (L[k]) return L[k];
    return L[k]=query(k,n);
}
ull qryR(int k){
    if (k<=1) return 0;
    if (R[k]) return R[k];
    return R[k]=query(1,k);
}
vector<ui> recover(int Nn){
    n=Nn;
    int l=1,r=n;
    vector<ui> a(n);
    L[1]=R[n]=query(1,n);
    while (l<r){
        X[r]=qryR(r)-qryR(r-1);
        Y[l]=qryL(l)-qryL(l+1);
        if (Y[l]<X[r]) a[r-1]=X[r],r--;
        else if (Y[l]>X[r]) a[l-1]=Y[l],l++;
        else if (Y[l]==X[r]){
            ui u=get(l),v=get(r);
            a[l-1]=u,a[r-1]=v;
            if (u<v){
                for (int i=l+1;i<r;i++){
                    X[i]=qryR(i)-qryR(i-1);
                    a[i-1]=X[i];
                }
                break;
            }
            if (v<u){
                for (int i=r-1;i>l;i--){
                    Y[i]=qryL(i)-qryL(i+1);
                    a[i-1]=Y[i];
                }
                break;
            }
        }
    }
    return a;
}
```
:::
