## 1. 题目大意
给定 $n,d$，求：
$$\sum_{k=1}^n \begin{bmatrix}n\\k\end{bmatrix} k^d$$
其中 $\begin{bmatrix}n\\k\end{bmatrix}$ 为无符号第一类斯特林数，表示将 $n$ 个元素划分为 $k$ 个环排列的方案数。

题意：统计所有长度为 $n$ 的排列。设一个排列的前缀最小值个数为 $k$，求所有排列的 $k^d$ 之和。

给定的条件：$1\le n \le 10^6,\ 0\le d \le 50$，有多组询问。

## 2. 思路分析
直接枚举 $k$ 不可行，$n \le 10^6$。所以我们可以利用斯特林恒等式对 $k^d$ 做幂展开化简。

### 推式子
普通幂转下降幂（第二类斯特林恒等式）：
$$k^d=\sum_{i=0}^d \begin{Bmatrix}d\\i\end{Bmatrix} k^{\underline{i}}$$
$k^{\underline{i}}=k(k-1)\cdots(k-i+1)$ 是下降幂，并且满足 $k^{\underline{i}}=i!\dbinom{k}{i}$。

代入原式得：
$$\begin{aligned}\sum_{0\le k\le n}\begin{bmatrix}n\\k\end{bmatrix} k^d&=\sum_{0\le k\le n}\begin{bmatrix}n\\k\end{bmatrix}\sum_{0\le i\le d}\begin{Bmatrix}d\\i\end{Bmatrix}k^{\underline{i}} \\&=\sum_{0\le i\le d}\begin{Bmatrix}d\\i\end{Bmatrix}\sum_{0\le k\le n}\begin{bmatrix}n\\k\end{bmatrix}k^{\underline{i}} \\&=\sum_{0\le i\le d}\begin{Bmatrix}d\\i\end{Bmatrix}i!\sum_{0\le k\le n}\begin{bmatrix}n\\k\end{bmatrix}\binom{k}{i} \\&=\sum_{0\le i\le d}\begin{Bmatrix}d\\i\end{Bmatrix}i!\begin{bmatrix}n+1\\i+1\end{bmatrix}\end{aligned}$$

其中第三步是通过给分母补一个 $i!$，让下降幂变成二项式系数，从而使得内层和式变成斯特林卷二项式系数的形式，可以使用斯特林恒等式化简：
$$\sum_{0\le k\le n}\begin{bmatrix}n\\k\end{bmatrix}\binom{k}{i}=\begin{bmatrix}n+1\\i+1\end{bmatrix}$$

最终化简式：
$${\sum_{0\le i\le d}\begin{Bmatrix}d\\i\end{Bmatrix}\cdot i!\cdot \begin{bmatrix}n+1\\i+1\end{bmatrix}}$$

因为 $d \le 50$，所以我们只需要 $\begin{bmatrix}x\\t\end{bmatrix},t\le d+1$ 的值，不需要完整的第一类斯特林表。
采用离线做法：先读入所有询问，按 $x=n+1$ 从小到大递推第一类斯特林数，遇到询问直接计算答案。单次询问复杂度 $O(d)$。

## 3. 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int MOD=998244353;
const int MAXN=1e6+10;
int t,n,d,st1[55][MAXN],st2[55][55],jc[55];
inline int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+(ch-'0');ch=getchar();}
    return x*f;
}
inline void write(int x){
    static char buf[20];int p=0;if(x==0)buf[p++]='0';
    while(x){buf[p++]=(x%10)+'0';x/=10;}
    for(int i=p-1;i>=0;--i)putchar(buf[i]);
    putchar('\n');
}
int main(){
    st2[0][0]=1;
    for(int d=1;d<=50;d++){
        for(int i=1;i<=d;i++){
            st2[d][i]=(1ll*i*st2[d-1][i]+st2[d-1][i-1])%MOD;
        }
    }
    jc[0]=1;
    for(int i=1;i<=50;i++){
        jc[i]=1ll*jc[i-1]*i%MOD;
    }
    st1[1][1]=1;
    for(int x=2;x<MAXN;x++){
        st1[1][x]=1ll*st1[1][x-1]*(x-1)%MOD;
        for(int t=2;t<=51;t++){
            st1[t][x]=(st1[t-1][x-1]+1ll*(x-1)*st1[t][x-1])%MOD;
        }
    }
    t=read();
    while(t--){
        n=read(),d=read();
        int m=n+1,ans=0;
        for(int i=0;i<=d;i++){
            int t=i+1;
            long long k=1ll*st2[d][i]*jc[i]%MOD;
            k=k*st1[t][m]%MOD;
            ans=(ans+k)%MOD;
        }
        write(ans);
    }
    return 0;
}

```
