好玩的构造。

下文中称 $A,B,C$ 为 $a_1,a_2,a_3$，相邻节点距离为 $1,2,3$ 称为 $A,B,C$ 点对。

发现点的编号不重要，不妨令 $p_i = i$。

考虑先把所有 $A$ 点对放在最前面，也就是连成一条链。

发现 $B$ 点对是好办的，只需要以一个点为中心，连成菊花即可。

如下图，以 $1$ 为中心，$(2,3),(3,4)$ 等距离为 $2$。

![](https://cdn.luogu.com.cn/upload/image_hosting/4ug1aky7.webp)

可以发现这个图中的结构能被构造出来，当且仅当第一个 $B$ 点对的起点，也就是上图中的 $2$ 号点，已经有任意一条连边。以这条边的另一端点为中心构造即可。

也就是说，只要有 $A \neq 0$，就能构造出满足所有 $A,B$ 限制的树。

这启发我们对 $C$ 点对做类似的操作。

考虑构造一个类菊花状物，以两个点为中心，在两边来回跳，如下图：

![图片2.png](https://cdn.luogu.com.cn/upload/image_hosting/illezd1q.webp)

具体地，从 $3$ 出发，$(3,4),(4,5)$ 等距离皆为 $2$。

类似地，发现这个结构能被构造，当且仅当从第一个 $C$ 点对的起点出发，有一条长为 $2$ 的链。以链上其余两个点，即图中 $1,2$ 为中心，构造即可。

考虑对于 $A,B,C \neq 0$ 的情况，这显然是好做的，把所有 $A$ 点对的限制满足后，一定天然地满足 $B$ 的约束，$B$ 构造完后也一定满足 $C$ 的约束，于是做完了。

接下来进入轰轰烈烈的大分讨环节。

发现 $N \ge 8$，也就是说，我们可以省去很多讨论。

对于 $A \neq 0,B \neq 0,C = 0$，等同于一般情况。

对于 $A \neq 0,B = 0,C = 0$，等同于一般情况。

对于 $A \neq 0,B = 0,C \neq 0$，分为 $A > 1$ 和 $A = 1$。

当 $A > 1$ 时，等同于一般情况。

当 $A = 1$ 时，由于 $N \ge 8$，$C \ge 7$，考虑构造下图：

![图片3.png](https://cdn.luogu.com.cn/upload/image_hosting/llt9x41i.webp)

结束点 $6$ 满足 $C$ 的约束，归约到一般情况。

对于 $A = 0,B \neq 0,C \neq 0$，按 $B$ 讨论。

当 $B \ge 3$，构造下图：

![图片4.png](https://cdn.luogu.com.cn/upload/image_hosting/nf4h64ge.webp)

使用了 $3$ 个 $B$ 点对，$1$ 个 $C$ 点对，结束点 $5$ 满足 $B,C$ 的约束，归约到一般情况。

当 $B = 2$，有 $C \ge 5$，构造下图：

![图片5.png](https://cdn.luogu.com.cn/upload/image_hosting/a4i9aplq.webp)

使用了 $2$ 个 $B$，$3$ 个 $C$，满足其余约束。

当 $B = 1$，有 $C \ge 6$，构造下图：

![图片6.png](https://cdn.luogu.com.cn/upload/image_hosting/ltdtvkn5.webp)

使用了 $1$ 个 $B$，$5$ 个 $C$，满足其余约束。

对于 $A = 0,B \neq 0,C = 0$，无解。

证明比较显然，树是二分图，每次只可能走到一边，一定无解。

对于 $A = 0,B = 0,C \neq 0$，有 $C \ge 7$，构造下图：

![图片7.png](https://cdn.luogu.com.cn/upload/image_hosting/i01wncpb.webp)

结束点满足 $C$ 的约束。

发现恰好要 $8$ 个点，这进一步证明了我们之前的猜想。

感觉比较显然，几个小构造手玩一下就出来了，真的有紫吗？

代码写的比较清楚，复杂度线性。

:::info[CODE]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
#define se second
#define pb push_back
#define pii pair<int,int>
const int inf=0x3f3f3f3f3f3f3f3f;
int T,n,m,q;
int A,B,C;
int p[201000];
void solve(){
    cin>>n>>A>>B>>C;
    if(A){
        if(B){
            if(C){
                for(int i=1;i<=A;i++){
                    cout<<i<<' '<<i+1<<'\n';
                }
                for(int i=1;i<=B;i++){
                    cout<<A+1+i<<' '<<A<<'\n';
                }
                int P=A+1,F=-1;
                for(int i=1;i<=C;i++){
                    cout<<A+B+1+i<<' '<<P<<'\n';
                    P+=F,F=-F;
                }
                for(int i=1;i<=n;i++){
                    cout<<i<<' ';
                }
                cout<<'\n';
            }
            else{
                for(int i=1;i<=A;i++){
                    cout<<i<<' '<<i+1<<'\n';
                }
                for(int i=1;i<=B;i++){
                    cout<<A+1+i<<' '<<A<<'\n';
                }
                for(int i=1;i<=n;i++){
                    cout<<i<<' ';
                }
                cout<<'\n';
            }
        }
        else if(C){
            if(A>=2){
                for(int i=1;i<=A;i++){
                    cout<<i<<' '<<i+1<<'\n';
                }
                int P=A-1,F=1;
                for(int i=1;i<=C;i++){
                    cout<<A+1+i<<' '<<P<<'\n';
                    P+=F,F=-F;
                }
                for(int i=1;i<=n;i++){
                    cout<<i<<' ';
                }
                cout<<'\n';
            }
            else{
                cout<<"1 2\n2 5\n1 4\n1 6\n3 6\n";
                int P=2,F=-1;
                for(int i=7;i<=n;i++){
                    cout<<P<<' '<<i<<'\n';
                    P+=F,F=-F;
                }
                for(int i=1;i<=n;i++){
                    cout<<i<<' ';
                }
                cout<<'\n';
            }
        }
        else{
            for(int i=1;i<=A;i++){
                cout<<i<<' '<<i+1<<'\n';
            }
            for(int i=1;i<=n;i++){
                cout<<i<<' ';
            }
            cout<<'\n';
        }
    }
    else if(B){
        if(C){
            if(B>=3){
                cout<<"1 4\n4 2\n2 5\n5 3\n";
                for(int i=1;i<=B-3;i++){
                    cout<<2<<' '<<5+i<<'\n';
                }
                int P=4,F=-2;
                for(int i=B+3;i<=n;i++){
                    cout<<P<<' '<<i<<'\n';
                    P+=F,F=-F;
                }
                for(int i=1;i<=n;i++){
                    cout<<i<<' ';
                }
                cout<<'\n';
            }
            else if(B==2){
                cout<<"1 6\n6 4\n4 2\n3 6\n3 5\n";
                int P=2,F=2;
                for(int i=7;i<=n;i++){
                    cout<<P<<' '<<i<<'\n';
                    P+=F,F=-F;
                }
                for(int i=1;i<=n;i++){
                    cout<<i<<' ';
                }
                cout<<'\n';
            }
            else{
                cout<<"1 7\n7 5\n5 2\n3 7\n1 6\n4 1\n";
                int P=2,F=3;
                for(int i=8;i<=n;i++){
                    cout<<P<<' '<<i<<'\n';
                    P+=F,F=-F;
                }
                for(int i=1;i<=n;i++){
                    cout<<i<<' ';
                }
                cout<<'\n';
            }
        }
        else{
            cout<<"-1\n";
        }
    }
    else{
        cout<<"4 7\n4 1\n1 6\n1 8\n3 8\n8 5\n5 2\n";
        int P=2,F=3;
        for(int i=9;i<=n;i++){
            cout<<P<<' '<<i<<'\n';
            P+=F,F=-F;
        }
        for(int i=1;i<=n;i++){
            cout<<i<<' ';
        }
        cout<<'\n';
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>T;
    while(T--) solve();
    return 0;
}
```
:::
