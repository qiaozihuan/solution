[P14538 [OII 2025] 市政委员会 / Giunta comunale
](https://www.luogu.com.cn/problem/P14538)

大战了好几天，完全失败。

## 题意

现在有一个数组 $a_1,a_2,a_3\cdots a_{100}$，$\forall a_i\in [1,99]$，显然，这个数组中一定存在两个数 $a_i=a_j$。

你可以给定区间 $[l,r]$ 和 $x$，表示查询是否存在 $i\in [l,r],a_i=x$。

你要在 $260$ 次查询内找到满足 $a_i=a_j$ 的 $a_i$。

## 思路

展示一下绝望的区的思考过程。

### $n^2$

笨蛋做法。

这个做法是显然的，对于每个位置 $i$，$1 \sim 100$ 都查询一次即可。总查询次数 $n^2$。

### $n\log n$

第一个想出的做法。

考虑二分，可以在 $\log n$ 次查询内很快地确定某个数字出现的位置。查询次数 $n\log n$。

### $3n$

注意到，对于一个区间 $[l,r]$，如果其中可能出现的数字个数为 $V$，那么我们可以用 $V$ 次查询确定区间 $[l,r]$ 内出现了哪些数字。

如果查询的区间长度 $len$ 不等于其间出现的数字个数 $tot$，那么有 $i,j\in [l,r]$ 满足 $a_i=a_j$。

考虑这样一个二分的过程：对于一个区间 $[l,r]$，其中可能出现的数字个数为 $V$，那么先用 $V$ 次查询查询 $[l,\frac{l+r}{2}]$，再用 $\frac{V}{2}$ 次查询查询 $(\frac{l+r}{2},r]$，找到重复元素所在的区间后再递归查找即可。

可以证明，这样最终一定可以找到重复出现的数字。最坏查询次数 $n+\frac{n}{2}+\frac{n}{2}+\frac{n}{4}+\cdots=3n$。

### $\approx 2.618n$

这步想了好久，还胡了好多错解，我是大笨蛋。

注意到在大多数情况下三分会略优于二分。

胡了个三分上去，发现比二分得分多，考虑黄金比例三分，稍微卡了卡，过了。

## 证明

设 $T(L)$ 为区间长度为 $L$ 时最劣情况下的查询次数，我们每次从第 $p$ 等分点分治。

所以每次分治左段长 $pL$，右端 $(1-p)L$，有：

$$T(L)\le L-1+\max(T(pL),pL+T((1-p)L)).$$

设 $T(L)=cL$，丢掉低次项，有

$$cL\approx L+\max(cpL,pL+c(1-p)L).$$

即

$$c=1+\max(cp,c(1-p)+p).$$

略微算一下，有 $\frac{1}{1-p}=1+\frac{1}{p}$ 时最优，此时左右分支最坏情况下的查询次数相等。

取正根有 $p=\frac{\sqrt{5}-1}{2}\approx 0.618$。

那么 $c=\frac{1}{1-p}\approx2.618$。

也就是说查询次数约为 $2.618n$。 

## 实现

```cpp
#include<bits/stdc++.h>
#define P 0.6180339887498949
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
// int main(){
//     //freopen(".in" , "r" , stdin);
//     //freopen(".out" , "w" , stdout);
    
//     return 0;
// }
int N_;
bool chiedi(vector<int> S, int x);
int solve(int l , int r , vector<int> C){
    int len = r - l + 1;
    if(len == 2)
        return C[0];
    int a = (int)(P * len + 0.5);
    if(a < 1)
        a = 1;
    if(a > len - 2)
        a = len - 2;
    int m = l + a - 1;
    vector<int> sl , sr;
    for(int i = l ; i <= m ; ++i)
        sl.push_back(i);
    for(int i = m + 1 ; i <= r ; ++i)
        sr.push_back(i);
    vector<int> D;
    for(int x : C)
        if(chiedi(sl, x))
            D.push_back(x);
    if(D.size() < a)
        return solve(l , m , D);
    for(int x : D)
        if(chiedi(sr, x))
            return x;
    bool flag[110] = {};
    for(int x : D)
        flag[x] = true;
    vector<int> C_;
    for(int x : C)
        if(!flag[x])
            C_.push_back(x);
    return solve(m + 1 , r , C_);
}
int delibera(int N){
    N_ = N;
    vector<int> C(N);
    for(int i = 0 ; i < N ; ++i)
        C[i] = i;
    return solve(0 , N , C);
}
```

$n=100$ 时，可以证明最坏查询次数约为 $T(n)=T(100)\approx254$。

急哭了。我怎么想不到 $0.6180339887498949$ 分。
