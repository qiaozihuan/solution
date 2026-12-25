# [P16913 [JLCPC 2026] Map1e](https://www.luogu.com.cn/problem/P16913)
## 题意
给定一个长度不超过 $1 \times 10^5$ 的数字串 $s$，定义 $R(k) = \underbrace{111\dots1}_{k \text{ 个 }}$，求出一个最大的 $k$，使得 $R(k) \mid s$。

## 思路
首先我们可以考虑对于一个 $k$，怎么在 $\log$ 或 $\sqrt{n}$ 的时间计算是否整除。

首先这个一堆 $1$ 不太好判断，所以我们就把两边乘上 $9$，去判断是否可以对 $\underbrace{999\dots9}_{k \text{ 个 }}$ 整除。

我们可以把原数字表示成每一位的和，我们设原数组为 $\overline{a_1a_2\cdots a_n}$，即：

$$a_1 \times 10^{n-1} + a_2 \times 10^{n-2} + \cdots + a_n \times 10^0$$

接着我们发现，我们可以把从右往左的连续 $k$ 位变为一组，然后提出一个 $R(k) \times 9$，接着就可以发现，对于数字，只需要把连续 $k$ 位取出，接着求和判断是否是 $R(k) \times 9$ 的倍数即可。

但我们不好直接提取出区间的数字，所有我们可以轻松想到使用哈希解决，对于一个连续区间，就可以快速求出他们的哈希值，接着需要判断哈希值的和是否是 $R(k)$ 的倍数，接着思考枚举的上限是多少。

首先我们设当前的段数是 $len$，段的总和为 $sum$，则有 $sum \le len \times (10^k - 1)$，且 $R(k) = \frac{10^k-1}{9}$，则最大的上限就是总和除以 $R(k)$，即为：

$$\frac{sum}{R(k)} \le \frac{len \times (10^k-1)}{\frac{10^k-1}{9}} = 9 \times len$$

所以我们从大到小枚举每个 $k$，求出总和的哈希值，然后从 $1$ 到 $9 \times len$ 枚举倍数，如果相等就满足条件，输出答案。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
const ll N = 2e5 + 5;
const ll M = 1e5 + 5;
const ll INF = 1e18;
const ll MOD = 1e9 + 7;
const ull base = 10;
int n;
string s;
ull hs1[N],hs2[N],p[N];
ull get_hs(int l,int r){
    return hs1[r] - hs1[l - 1] * p[r - l + 1];
}
void work(){
    cin >> s;
    n = s.size(),s = " " + s;
    p[0] = 1;
    for(int i = 1;i <= n;i++){
        hs1[i] = hs1[i - 1] * base + s[i] - '0';
        hs2[i] = hs2[i - 1] * base + 1; //预处理R(k)的哈希值
        p[i] = p[i - 1] * base;
    }
    for(int len = n;len >= 1;len--){
        int d = (n + len - 1) / len;
        ull sum = 0;
        for(int i = 0;i < d;i++){
            int R = n - i * len,L = (R >= len) ? R - len + 1 : 1; //段不能越界。
            sum += get_hs(L,R);
        }
        ull rk = hs2[len];
        for(int i = 0;i <= 9 * d;i++){
            if(sum == rk * i){
                cout << len << "\n";
                return;
            }
        }
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    //freopen("ones.in","r",stdin);
    //freopen("ones.out","w",stdout);
    int oT_To = 1;
    cin >> oT_To;
    while(oT_To--){ work();}
    return 0;
}
```
