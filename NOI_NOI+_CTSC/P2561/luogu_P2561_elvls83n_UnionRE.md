本题解默认你会 Polya 定理，否则移步至 [P4980 【模板】Pólya 定理](https://www.luogu.com.cn/problem/P4980)。

我们考虑分析置换环个数。

### 旋转

手模几组，会发现只有两种情况：
1. 三个三个配对。
2. 三个三个配对，中间剩一个。

这种置换环数量为 $\lceil\dfrac{\frac{n(n+1)}{2}}{3}\rceil=\lceil\frac{n(n+1)}{6}\rceil$。

### 翻转

首先我们发现中间不翻转的点（在对称轴上）共有 $\lceil\dfrac{n}2\rceil$ 个。

剩下 $\dfrac{n(n+1)}2-\lceil\dfrac{n}2\rceil$ 个点，两两配对，置换环个数 $\dfrac{\frac{n(n+1)}2-\lceil\frac{n}2\rceil}{2}+\lceil\dfrac{n}2\rceil$。

用高精度计算即可。代码中的 `lint` 为高精度。

```cpp
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n;
    cin>>n;
    int rpow=ceil(n*(n+1)*1.0/6);//旋转
    int dpow=ceil(n*1.0/2)+(n*(n+1)/2-ceil(n*1.0/2))/2;//对称
    lint ans=(qpow(2,n*(n+1)/2)+qpow(2,rpow)*2+qpow(2,dpow)*3)/((lint)6);
    ans.write();
    return 0;
}

```
