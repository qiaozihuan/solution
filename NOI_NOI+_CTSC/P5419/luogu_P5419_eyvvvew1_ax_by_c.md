下标从 $0$ 开始。

根据所给的提示不难得出，$n$ 点 $m$ 边不同权值无向图一定存在长度为 $\lceil\frac{2m}{n}\rceil$ 的权值单调上升路径。（给每个点一个指针，按权值从小到大交换对应两点指针。$n$ 个指针共移动 $2m$ 步，必有至少移动了 $\lceil\frac{2m}{n}\rceil$ 步的。）

于是直接猜测答案为 $n-1$。考虑将所有边分为 $n-1$ 组每组 $\frac{n}{2}$ 条边，只要每组的边无交就可以按组依次赋值完成构造了。

分组相关构造考虑模意义。先不考虑 $n-1$，令 $(i,j)$ 分入第 $(i+j)\bmod (n-1)$ 组。此时每组缺一条边是 $(w2^{-1},w2^{-1})$，再加一条 $(w2^{-1},n-1)$ 正好分完。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace ax_by_c{
typedef pair<int,int> pii;
constexpr int N=505;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
int n,idx,ans[N][N];vector<pii>a[N];
void main(){
    n=frint();rep(i,0,n-2){rep(j,i+1,n-2)a[(i+j)%(n-1)].pb({i,j});a[i*2%(n-1)].pb({i,n-1});}
    rep(_,0,n-2)for(auto w:a[_])ans[w.first+1][w.second+1]=++idx;
    rep(i,1,n-1)rep(j,i+1,n)wrint(ans[i][j]),putchar(" \n"[j==n]);
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 512000
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
