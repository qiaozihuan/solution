在一个对称性如此之高的模型中把一个点单独拎出来是怎么想得到的啊？？

一个不太一样的做法。

由题目中的证明可知最长上升路径长度至少为 $n-1$，要取到这个下界，只需要把完全图的 $\frac {n(n-1)}2$ 条边划分为 $n-1$ 个完美匹配即可。

正常的想法是尝试找一些对称性较高的，且可以被重复旋转多次不产生重复的边的结构。自然想到如左图的结构，其旋转 $\frac n2$ 次后可得到类似右图的结构。


| ![](https://cdn.luogu.com.cn/upload/image_hosting/itb637sm.png) | ![](https://cdn.luogu.com.cn/upload/image_hosting/2cafohai.png) |
|:-:|:-:|



我们还需要 $\frac n2-1$ 组完美匹配，观察一下这个图，可以发现所有满足 $|i-j|\bmod 2=1$ 的边还未被分组。把剩下的边画出来再看看。

![](https://cdn.luogu.com.cn/upload/image_hosting/5ucn0yfj.png)

剩下的边形成了若干个环。由于 $n$ 为偶数且步长为奇数，因此这个环一定都是偶环，显然可以把一个偶环拆成两组匹配。这样，对于每个奇数 $x$，找到所有满足 $|i-j|=x$ 的边，将这些边形成的环拆开即可。注意可能形成不止一个环，此时需要把每个环都拆开。这样恰好还能构造出 $\frac n2$ 组完美匹配。

还有一点问题。上面的构造需要满足 $\frac n2$ 为奇数。否则，中间那条直径在旋转 $\frac n4$ 次后中间那条直径会被重复选择两次。

![](https://cdn.luogu.com.cn/upload/image_hosting/usyljsxa.png)

解决办法也是简单的。只需要将 $n$ 个点分为两组，容易划分出只在两组之间连边的 $\frac n2$ 组完美匹配（循环位移即可）。两组内部的边互不影响，分别处理，不断递归直到当前处理的点集大小不是 $4$ 的倍数即可。

```cpp
#include<bits/stdc++.h>
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,l,r) for(int i=(l);i>=(r);i--)
using namespace std;
int rd() {int x=0,f=1;char c=getchar();while(!isdigit(c))f=c=='-'?-1:f,c=getchar();while(isdigit(c))x=x*10+(c^48),c=getchar();return x*f;}
const int N=505;
int n,bel[N][N],cur[N];
bool vis[N];
void solve(vector<int> V) {
    int n=V.size(),cur=0;
    if(n%4==0) {
        n/=2,cur=n-1;
        vector<int> A,B;
        rep(i,0,n*2-1) (i&1?A:B).push_back(V[i]);
        solve(A),solve(B);
        rep(x,0,n-1) {
            cur++;
            rep(i,0,n-1) bel[A[i]][B[(i+x)%n]]=cur;
        }
        return;
    }
    rep(i,0,n/2-1) {
        cur++;
        bel[V[i]][V[i+n/2]]=cur;
        for(int x=i+n/2-1,y=(i+n/2+1)%n;x>i;x--,y=(y+1)%n) bel[V[x]][V[y]]=cur;
    }
    for(int x=1;x<n/2;x+=2) {
        vector<int> A,B;
        memset(vis,0,sizeof(vis));
        rep(i,0,n-1) if(!vis[i]) {
            vector<int> C={i};vis[i]=1;
            for(int j=(i+x)%n;j!=i;j=(j+x)%n) C.push_back(j),vis[j]=1;
            for(int x:C) A.push_back(x);
            C.push_back(C.front()),C.erase(C.begin());
            for(int x:C) B.push_back(x);
        }
        assert(A.size()==B.size());
        int k=A.size();
        cur++;rep(i,0,k/2-1) bel[V[A[i*2]]][V[A[i*2+1]]]=cur;
        cur++;rep(i,0,k/2-1) bel[V[B[i*2]]][V[B[i*2+1]]]=cur;
    }
}
signed main() {
    n=rd();
    vector<int> V;
    rep(i,1,n) V.push_back(i);
    solve(V);
    rep(i,1,n) rep(j,i+1,n) {
        int x=bel[i][j]|bel[j][i];
        printf("%d%c",n/2*(x-1)+(++cur[x])," \n"[j==n]);
    }
    return 0;
}
```
