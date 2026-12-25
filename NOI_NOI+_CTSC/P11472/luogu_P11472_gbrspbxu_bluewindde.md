题意等价于选择一个下标集合 $S$，记 $A = \bigoplus\limits_{x \in S} a_x, B = \bigoplus\limits_{x \in S} b_x$，最大化 $\min(A, B)$。

二分答案 $k$，考虑判断能否使得 $\min(A, B) \geqslant k$。

为了使 $a_i, b_i$ 同时选中或不选，设 $c_i = a_i \cdot 2^{31} + b_i$。求 $c$ 的线性基 $p$。

记 $x$ 的二进制下第 $i$ 位为 $x_i$，最低位是第 $0$ 位。从第 $31$ 位到第 $0$ 位依次遍历满足限制的 $A$，设处理到第 $i$ 位：

- 维护变量 $x$ 表示高于当前位的所有位与 $k$ 中对应位都相同的，可以由线性基高于当前位的位异或得到的最大的 $x$；
- 若 $k_i = 1, x_{i+31} = 1$，继续处理下一位。
- 若 $k_i = 1, x_{i+31} = 0$，需要将这一位变成 $1$ 以满足限制，如果 $p_{i+31}$ 不存在则结束遍历，否则将 $x$ 异或上 $p_{i+31}$，继续处理下一位。
- 若 $k_i = 0, x_{i+31} = 1$，如果保持 $x[i+31] = 1$，必有 $x > k$，所以低于当前位的位没有任何限制，求出可以由 $x \bmod 2^{31}$ 与线性基低于当前位的位异或得到的最大的 $z \bmod 2^{31}$，若 $z \bmod 2^{31} \geqslant k$，则 $k$ 可行。注意为了维持遍历到下一位时 $k_i$ 与 $x_{i+31}$ 相同，最后需要将 $x_{i+31}$ 变为 $0$。
- 若 $k_i = 0, x_{i+31} = 0$，如果可以使得 $x_i$ 变为 $1$，即 $p_{i+31}$ 存在，则变成上一类的情况。
- 最后，如果循环没有中途退出，你会得到 $x = k$，求出可以由 $x \bmod 2^{31}$ 与线性基低于当前位的位异或得到的最大的 $z \bmod 2^{31}$，若 $z \bmod 2^{31} \geqslant k$，则 $k$ 可行。

处理 $62$ 个位的前缀线性基（注意前缀线性基是 $31$ 位而不是 $62$ 位）之后容易求出 $z \bmod 2^{31}$。

时间复杂度 $O(\sum n \log V + T \log^3 V)$，其中 $V = 2^{31}$。

```cpp
#include<iostream>
#include<array>

#define int unsigned long long

using namespace std;

const int mask=(1ll<<31)-1;

template<int v>
struct basis{
    array<int,v>a;
    inline void clear(){a.fill(0);}
    inline int operator[](int x)const{return a[x];}
    inline int& operator[](int x){return a[x];}
    inline void insert(int x){
        for(int i=v-1;~i;--i)
            if((x>>i)&1){
                if(!a[i]){
                    a[i]=x;
                    return;
                }
                x^=a[i];
            }
    }
    inline int mx(int x=0)const{
        for(int i=v-1;~i;--i)
            x=max(x,x^a[i]);
        return x;
    }
};

int n;
int a[200005];

basis<62>p;
basis<31>f[63];

static inline void solve(){
    p.clear();
    cin>>n;
    for(int i=1;i<=n;++i)
        cin>>a[i];
    for(int i=1;i<=n;++i){
        int x;
        cin>>x;
        p.insert(a[i]<<31|x);
    }
    f[0].clear();
    f[0].insert(p[0]&mask);
    for(int i=1;i<62;++i){
        f[i]=f[i-1];
        f[i].insert(p[i]&mask);
    }
    int l=0;
    int r=mask;
    int ret=0;
    while(l<=r){
        int mid=(l+r)>>1;
        int x=0;
        int mx=0;
        bool ok=true;
        for(int i=30;~i;--i){
            if((mid>>i)&1){
                if(!((x>>(i+31))&1)){
                    if(!p[i+31]){
                        ok=false;
                        break;
                    }
                    x^=p[i+31];
                }
            }else{
                if((x>>(i+31))&1){
                    mx=max(mx,f[i+30].mx(x&mask));
                    if(p[i+31])
                        x^=p[i+31];
                }else if(p[i+31])
                    mx=max(mx,f[i+30].mx((x^p[i+31])&mask));
            }
        }
        if(ok)
            mx=max(mx,f[30].mx(x&mask));
        if(mx>=mid){
            ret=mid;
            l=mid+1;
        }else
            r=mid-1;
    }
    cout<<ret<<'\n';
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    int T;
    cin>>T;
    while(T--)
        solve();
    return 0;
}
```
