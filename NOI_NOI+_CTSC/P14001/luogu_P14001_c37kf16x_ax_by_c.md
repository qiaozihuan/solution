基于进制的做法用不满限制，故没有什么前途。

考虑将 $0\sim M-1$ 的数看成点，数对看成边，$(W_1,W_2,W_3)$ 对应 $\{(W_1,W_2),(W_1,W_3),(W_2,W_3)\}$ 这个边集（可能有重复的），我们需要构造出 $N$ 个不交的边集。

先考虑三元环。一个经典的在完全图中构造三元环的方式是 $(i,j,(2m-i-j)\bmod m)$，这个方式只有在其中两个数相同时可能无法构造出三元环，也就是说至少构造出了 $\frac{M(M-1)}{6}-M$ 个三元环（实际可能超过）。

写一个程序来计算一下发现离 $N^*$ 还差一点，但是注意到在上面的方式中自环一直没用到，而每个自环也是合法的点集。加上这一部分，发现刚好是 $N^*$（？？？），于是做完了。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define pb push_back
#define clr clear
using namespace std;
constexpr int N=3083822;
constexpr int M=4305;
int a[M][M],x[N],y[N],z[N];
int setup(int m){
    int idx=0;
    rep(i,0,m-1)rep(j,i+1,m-1){
        int k=(m*2-i-j)%m;
        if(j<k)a[i][j]=a[j][i]=a[i][k]=a[k][i]=a[j][k]=a[k][j]=idx,x[idx]=i,y[idx]=j,z[idx]=k,idx++;
    }
    rep(i,0,m-1)a[i][i]=idx,x[idx]=y[idx]=z[idx]=i,idx++;
    return idx;
}
vector<int> tmp;
vector<int> encode(int n){tmp.clr(),tmp.pb(x[n]),tmp.pb(y[n]),tmp.pb(z[n]);return tmp;}
int decode(int p,int q){return a[p][q];}
```
:::
