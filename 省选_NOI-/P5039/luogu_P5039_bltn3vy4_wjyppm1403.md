首先不难~~通过询问物竞同学~~，发现这个操作可以类比为相对运动，直接看作给当前边加 $1$ 即可。

然后我们考虑让第 $\texttt{lab}$ 个边成为最小生成树的边应该如何操作。考虑 Kruskal 的过程，从边权较小的边开始考虑，每次连边将两个连通块连起来，直到最后连通块包含 $n$ 个点的时候那么就是最小生成树。

我们考虑解决前面，边权较小，首先考虑到我们不可能动第 $\texttt{lab}$ 个边的边权，否则一定不优。那么也就是说边权固定，我们只需要考虑小于第 $\texttt{lab}$ 个边的边权的边即可，一个边要想被踢出最小生成树的代价必定是 $d_{\texttt{lab}}-d_{x}+1$。

接着我们考虑连通块如何解决，若最小生成树包含指定边那么也就是说选择这条边的时候，$x_{\text{lab}}$ 和 $y_{\text{lab}}$ 还没有连通。那么现在问题转化为删掉最少的边，使得考虑完小于边权的边的时候 $x_{\text{lab}}$ 和 $y_{\text{lab}}$ 还没有连通。没看懂？我把删改成割掉最少的边，这下看懂了，直接建图即可跑最小割即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int MN=5e5+15,INF=0x3f3f3f3f;
int n,m,lab,x[MN],y[MN],d[MN];

namespace Dinic{
   int dinic(int S,int T){ //源点和汇点
        // 此处省略 Dinic 板子
   }
}using namespace FYDinic;

int main(){
    cin>>n>>m>>lab;
    for(int i=1;i<=m;i++){
        cin>>x[i]>>y[i]>>d[i];
    }
    for(int i=1;i<=m;i++){
        if(d[i]<=d[lab]&&i!=lab){
            cerr<<x[i]<<' '<<y[i]<<' '<<d[lab]-d[i]+1<<'\n';
            add(x[i],y[i],d[lab]-d[i]+1,1);
            add(y[i],x[i],d[lab]-d[i]+1,1);
        }
    }
    cout<<dinic(x[lab],y[lab]);
    return 0;
}
```
