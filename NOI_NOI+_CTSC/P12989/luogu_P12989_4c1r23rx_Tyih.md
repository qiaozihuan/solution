# Solution

神秘题。可以看一下[这里](https://www.cs.cmu.edu/puzzle/puzzle2_and_solution.pdf)（虽然好像是全英文的）。

假设如果是一个长度为 $n$ 的串，应该怎么做。

首先很好证明如果 $n$ 为大于 $1$ 的奇数一定无解，可以构造一种方式使其不全为 $0$。

可以类似的得出如果 $n$ 包含不为 $1$ 奇数时，即比如说 $n=6$ 时，一定有一种方法使得 $1,3,5$ 不全为 $0$，所以也是无解的。

所以有解至少要满足 $n$ 为 $2$ 的自然数次幂。

接下来构造一种方法，不需要 $N_i$ 就能使其全部变为 $0$。

先考虑 $n=2$。

首先如果为 $00$ 就直接结束了，如果为 $11$ 可以进行一次 $11$ 操作将其变为 $0$。

但是如果为 $01$ 或 $10$（本质其实是一样的）我们可以进行一次 $01$ 操作，那么 $1$ 的个数一定会变为偶数个，再进行一次 $11$ 操作就行了。

因此只需要按照顺序进行 $11,01,11$ 就一定可以变为 $00$。

对于 $n>2$ 的情况，可以通过递归来构造方法。

具体来说，将这个二进制串看成 $A_1,A_2,\dots,A_{\frac{n}{2}},B_1,B_2,\dots,B_{\frac{n}{2}}$，假设我们知道了为 $\frac{n}{2}$ 的操作，那么可以考虑先将其看作 $A_1\oplus B_1,A_2\oplus B_2,\dots A_{\frac{n}{2}}\oplus B_{\frac{n}{2}}$，先将这个变为全 $0$ 的串，那么可以保证 $A_1=B_1,\dots,A_{\frac{n}{2}}= B_{\frac{n}{2}}$，就可以忽略后面一半的串，只当作长度为 $\frac{n}{2}$ 的串来操作。

可以用归纳法证明操作次数为 $2^n-1$。

# Code

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
//#define Tp template<typename T>
//#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e5+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
namespace H_H{
    int query(int v){
        for(int i=0;i<8;i++) cout<<((v>>i)&1);
        cout<<'\n';cout.flush();
        int res;cin>>res;
        return res;
    }
    vector<int> Init(int n){
        if(n==1) return {1};
        if(n==2) return {3,1,3};
        auto t1=Init(n/2);
        vector<int> t2;
        for(int v:t1){
            int tp=0;
            for(int i=0;i<(n/2);i++){
                if((v>>i)&1) tp|=(1<<i)|(1<<(i+n/2));
            }
            t2.pb(tp);
        }
        vector<int> ans;
        for(int i=0;i<(1<<(n/2));i++){
            for(int v:t2) ans.pb(v);
            if(i<(1<<(n/2))-1) ans.pb(t1[i]);
        }
        return ans;
    }
    int cnt;
    vector<int> d;
    void solve(){
        for(int v:d){
            int tp=query(v);
            if(!tp) return ;
        }
    }
    int main(){
        d=Init(8);
        int T=1;cin>>T;
        while(T--) solve();
        return 0;
    }
}
int main(){ 
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    IOS;H_H::main();
    return 0;
}
```
