## 题目分析

首先你发现这个东西一定是沿着 $A,B,C$ 顺序变化的，不会反过来造成影响。

先考虑较弱的计数问题，你已经有了一个集合 $S$。对于所有 $id\in S$ 的 $a_id$ 全部挪移进了 $C$，剩余的留在 $A,B$ 的方案。那显然你移动到 $C$ 的数可以直接挪动过去，或者通过 $B$ 中转；需要滞留的数如果在最后可以留在 $A$，否则需要放进 $B$。

你考虑对原问题 DP，首先你肯定需要记录一维表示当前是第 $i$ 次操作。其次这个问题相比弱化版需要决策去不去 $C$，决策的顺序是 $1\sim n$ 每一个数，所以记录当前刚决策完 $j$。然后你发现一个通过 $B$ 中转的数在完成中转之前不能被下一个滞留的数挡住，所以需要记录 $k$ 表示钦定还有 $k$ 数在栈顶应该被弹出做贡献。最后由于空的操作可以忽略，前两个比较容易，对于第三个要求栈是空的，记录 $fl$ 表示当前是否已经决定滞留某个数。判定栈是空的需要 $fl=0,k=0$。综上状态时 $f_{i,j,k,fl}$，表示什么上面已经写了。

接下来考虑转移，首先根据 $o$ 跳过其中一部分。第一种操作就是直接做转移或者当 $j=n$ 时弹空；第二种可以选择钦定入栈或者放弃，也可以 $j=n$ 弹空；第三种可以用来弹栈把钦定过的弹出来。由于算贡献的时候 $a_j$ 需要贡献方案数次，所以类比 $f$ 记录一个 $g$ 表示方案数，转移也比较类似。

最后结果时 $f_{m,0\sim n,0,0/1}$。

最后我同学 CSP-S T4 因为 MLE 挂了 $100$ 分，所以检查空间发现爆了，空间复杂度 $O(n^2m)$，常数不小。但是我们 $f_i,g_i$ 总是从 $f_{i-1},g_{i-1}$ 转移，所以直接滚动数组，空间是 $O(n^2+m)$ 的。时间的话就是枚举的那些东西，复杂度 $O(Tn^2m)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=202,p=998244353;
int T,Id,n,m,a[N],able[N<<1][4],tmp1[N][N][2],tmp2[N][N][2],f[N][N][2],g[N][N][2],ans;
void clear(){
    memset(f,0,sizeof(f)),memset(g,0,sizeof(g));
    ans=0;
    return;
}
void task(){
    clear();
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1,o;i<=m;i++){
        cin>>o;
        able[i][1]=(o&1),able[i][2]=((o>>=1)&1),able[i][3]=((o>>=1)&1);
    }
    g[0][0][0]=1;
    for(int i=1;i<=m;i++){
        memcpy(tmp1,f,sizeof(tmp1)),memcpy(tmp2,g,sizeof(tmp2)),
        memset(f,0,sizeof(f)),memset(g,0,sizeof(g));
        for(int j=0;j<=min(n,i);j++)
            for(int k=0;k<=j;k++)
                for(int fl=0;fl<2;fl++){
                    if(able[i][1]&&j>0)
                        (f[j][k][fl]+=tmp1[j-1][k][fl]+a[j]*tmp2[j-1][k][fl])%=p,(g[j][k][fl]+=tmp2[j-1][k][fl])%=p;
                    if(able[i][2]&&j>0){
                        if(k>0)
                            (f[j][k][fl]+=tmp1[j-1][k-1][fl]+a[j]*tmp2[j-1][k-1][fl])%=p,(g[j][k][fl]+=tmp2[j-1][k-1][fl])%=p;
                        else if(fl)
                            (f[j][k][fl]+=tmp1[j-1][k][0])%=p,(g[j][k][fl]+=tmp2[j-1][k][0])%=p,
                            (f[j][k][fl]+=tmp1[j-1][k][1])%=p,(g[j][k][fl]+=tmp2[j-1][k][1])%=p;
                    }
                    if(able[i][3]&&j>0)
                        (f[j][k][fl]+=tmp1[j][k+1][fl])%=p,(g[j][k][fl]+=tmp2[j][k+1][fl])%=p;
                    if(able[i][1]&&j==n)
                        (f[j][k][fl]+=tmp1[j][k][fl])%=p,(g[j][k][fl]+=tmp2[j][k][fl])%=p;
                    if(able[i][2]&&j==n)
                        (f[j][k][fl]+=tmp1[j][k][fl])%=p,(g[j][k][fl]+=tmp2[j][k][fl])%=p;
                    if(able[i][3]&&!k&&!fl)
                        (f[j][k][fl]+=tmp1[j][k][fl])%=p,(g[j][k][fl]+=tmp2[j][k][fl])%=p;
                }
    }
    for(int i=0;i<=n;i++)
        (ans+=f[i][0][0]+f[i][0][1])%=p;
    return println("{}",ans);
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T>>Id;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
