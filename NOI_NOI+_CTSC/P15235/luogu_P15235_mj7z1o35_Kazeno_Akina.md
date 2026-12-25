挺有意思的思维题，但是真有紫吗？

首先会注意到题面要求是由偶数个数异或出答案，考虑到如果除去偶数这个限制就是一个经典线性基题了，所以我们尽量把这个条件转化为若干个数的自由异或。

那么偶数个数怎么被自由异或出来呢？一个自然的想法是，把所有两个数的异或和都捞出来，它们的自由异或就是对的。这个想法正确性显然，可行性没有，因为 $l$ 和 $r$ 实在太大了。

于是考虑一个进一步的结论：只需要所有相邻数对的异或即可。而这也是比较好理解的。根据上面的第一版想法，这一版本的本质是把两个不相邻的数的异或和转化为一连串的相邻数对异或和的异或和。

从而我们只需要考虑所有相邻数对异或和插进线性基里之后有多少个即可。

我们很容易发现这种异或和的结果只可能是形如 $2^{x}-1$，其中 $x$ 是任意自然数的形式。而这类数只要经过了去重，它们内部是不存在异或和为 $0$ 的非空子集的，也就是说只需要统计有多少种 $x$ 即可。而统计 $x$ 只需要从 $0$ 开始枚举一下，对每个 $x$ 做 $O(1)$ 的判定。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
int q;
long long l,r;
string s[63];
inline long long calc(long long l,long long r,long long x){return r/x-l/x;}
inline int cnt(long long l,long long r){
    if(l>r) return 0;
    int res(0);
    long long rec(r-l),r1;
    for(int c(1);c<=61;++c) res+=(rec>(r1=calc(l,r,(1ll)<<c))),rec=r1;
    return res;
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> q;
    for(int i(0);i<=61;++i) s[i]=to_string(((1ll)<<i)-1);
    while(q--) cin >> l >> r,cout << s[cnt(l,r)] << '\n';
    return 0;
}
```
