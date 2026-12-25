## Solution
不妨设
- $k=\left\lfloor\log_2 n\right\rfloor$
- $t=2^{k+1}-1$

一个选的数尽量少的构造是 $2^k,2^k-1$。但是这样可能选不够 $m$ 个。

注意到 $2i$ 和 $2i+1$ 的异或和为 $1$。选择一组形如 $(2i,2i+1)$ 的二元组加入答案，会翻转末位，加入两组则不变。

因此，当 $m\bmod 4=2$ 时我们可以直接在 $\{2^k,2^k-1\}$ 这个初始集合基础上加入若干**对**二元组。

这启发我们分讨 $m\bmod 4$ 的值并分别处理，具体地

|$m\bmod 4$|初始集合|加入二元组数|
|:-:|:-:|:-:|
|$0$|$\{2^k,2^k-2\}$|$(m-2)/2$|
|$1$|$\{2^k,2^k-1,1\}$|$(m-3)/2$|
|$2$|$\{2^k,2^k-1\}$|$(m-2)/2$|
|$3$|$\{2^k,2^k-2,1\}$|$(m-3)/2$|

需要特判掉大量边界情况，具体见代码。
## Code
```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i(a);i<b;++i)
#define per(i,a,b) for(int i(a);i>b;--i)
#define rept(i,a,b) for(int i(a);i<=b;++i)
#define pert(i,a,b) for(int i(a);i>=b;--i)
#define pb push_back
#define eb emplace_back
using namespace std;
constexpr int N=1e5+5;
vector<int> ans;
inline int xorPrefix(int n){  // 1~n的异或和，经典结论
    switch(n&3){
        case 1:return 1;
        case 2:return n+1;
        case 3:return 0;
        default: return n;
    }
}
vector<int> solve(int n,int m){
    int k=__lg(n),tgt=(1<<k+1)-1;
    ans.clear();
    if(n==1) return {1};
    if(n==2) return ans=m==2?vector<int>({1,2}):vector<int>();
    if(n==3){
        if(m==1) ans={3};
        else if(m==2) ans={1,2};
        return ans;
    }
    if(m==1) return ans=n==tgt?vector<int>({n}):vector<int>();
    if(m==2) return {1<<k,(1<<k)-1};
    if(m==3) return {1<<k,(1<<k)-2,1};
    if(n==m){
        if(xorPrefix(n)==tgt){
            rept(i,1,n) ans.eb(i);
            return ans;
        }
        return {};
    }
    if(n==m+1){
        int x=xorPrefix(n)^tgt;
        if(x>=1&&x<=n){
            rept(i,1,n) if(i^x) ans.eb(i);
        }
        return ans;
    }
    if(n==m+2){
        int x=xorPrefix(n)^tgt;
        rept(i,1,n){
            int j=x^i;
            if(j!=i&&j>=1&&j<=n){
                rept(k,1,n) if(k!=i&&k!=j) ans.eb(k);
                return ans;
            }
        }
        return vector<int>();
    }
    switch(m&3){
        case 0:ans={1<<k,(1<<k)-2};break;
        case 1:ans={1<<k,(1<<k)-1,1};break;
        case 2:ans={1<<k,(1<<k)-1};break;
        case 3:ans={1<<k,(1<<k)-2,1};
    }
    m=(m-ans.size())>>1;
    auto ori=ans;
    for(int i=2;m&&i+1<=n;i+=2){
        if(find(ori.begin(),ori.end(),i)!=ori.end()||
           find(ori.begin(),ori.end(),i+1)!=ori.end()) continue;
        ans.eb(i);
        ans.eb(i+1);
        --m;
    }
    if(m) return {};
    return ans;
}
int main(){
    int T;
    cin>>T;
    while(T--){
        int n,m;
        cin>>n>>m;
        auto ans=solve(n,m);
        if(ans.empty()) cout<<"-1\n";
        else{
            for(int x:ans) cout<<x<<' ';
            cout<<'\n';
        }
    }
    return 0;
}
```
