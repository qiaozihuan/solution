## Problem
[https://www.luogu.com.cn/problem/P6944](https://www.luogu.com.cn/problem/P6944)
## Analysis
参考了 dalao 的 [blog](https://www.luogu.com.cn/article/gh3s8b6e)
### Step one
作为一个概率小白，首先要做的就是读懂题意：

做概率题，重点是结果与其出现次数，中间过程不太重要，于是直接考虑最终结果 $a_1,a_2,...,a_n$（未排序）的概率。在这 $d$ 天中，每个人都选择 $a_i-1$ 天增加宝石，则有 $\frac{d!}{\prod_{i=1}^{n}(a_i-1)! }$（多重集合排列），而对于每个人这 $a_i-1$ 天分别可以选择已有的宝石中分裂的方案数为 $(a_i-1)!$，所以最终结果的方案数为：
$$ \frac{d!}{ {\prod_{i=1}^{n}(a_i-1)!} }\cdot {\prod_{i=1}^{n}(a_i-1)!}=d!$$
**于是得出每种结果等概率出现！**
### Step two
然后题意转化为：选取满足 $\sum a_i=n+d$ 的 $a$ 前 $r$ 大数之和的期望。

由于初始每个人都有一个宝石，于是令 $b_i=a_i-1$，求 $\sum b_i=d$ 的期望。算答案是再加上 $r$ 就行。
### Step three
利用动态规划解决该问题。
#### 状态设计
设 $f[i][j]$ 表示 $j$ 这个数被划分成 $i$ 个非负整数的方案数。设 $g[i][j]$ 表示 $j$ 这个数被划分为 $i$ 个非负整数前 $r$ 大的和。

答案即为 $\frac{g[n][d]}{f[n][d]}+r$。
#### 状态转移
对于 $f$，每次转移考虑当前 $i$ 个数中有多少个正整数，先对他们分 1，再将剩余的继续分给他们。
$$ f[i][j]=\sum_{k=0}^{\min\{i,j\}}\binom{i}{k}f[k][j-k]$$
对于 $g$，同样考虑，注意要加上额外贡献。
$$g[i][j]=\sum_{k=0}^{\min\{i,j\}}{g[k][j-k]+f[k][j-k]\cdot \min(r,k)}$$
##  AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long double ld;
const int N=510;
int n,d,r;
double C[N][N];
double f[N][N],g[N][N];
void init(){
    C[0][0]=1;
    for(int i=1;i<=500;i++){
        for(int j=0;j<=i;j++){
            if(!j) C[i][j]=1;
            else C[i][j]=C[i-1][j]+C[i-1][j-1];
        }
    }
}
signed main(){
    scanf("%d%d%d",&n,&d,&r);
    init();
    for(int i=0;i<=n;i++) f[i][0]=1;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=d;j++){
            for(int k=0;k<=min(i,j);k++){
                f[i][j]+=C[i][k]*f[k][j-k];
                g[i][j]+=C[i][k]*(g[k][j-k]+f[k][j-k]*min(r,k));
            }
        }
    }
    printf("%.10lf",r+g[n][d]/f[n][d]);
    return 0;
}
```
