其实是一道不难想的树形 dp。下位蓝上位绿都说得过去。

---

令 $1$ 为黑，$0$ 为白。有一个性质：如果以 $x$ 为根的子树内有奇数个黑点，则 $x$ 向父节点的边会对答案产生贡献，否则就不会。交换等价于把一个白点染黑并把一个黑点染白。

先考虑有偶数个黑点的情况。

定义 $f_{x,(0/1/2/3)}$ 表示以 $x$ 为根的子树里没有对点染色/染黑了一个点/染白了一个点/染黑了一个点且染白了一个点时 $x$ 为根的子树对答案产生的贡献。考虑转移。

将 $x$ 遍历上一个子节点在状态存入 $g$，即 $g \leftarrow f_{x}$，考虑遍历到了新的节点 $v$，则：

$$
f_{x,0} \leftarrow g_0 + f_{v,0} \\
f_{x,1} \leftarrow \min(g_0+f_{v,1},g_1+f_{v,0}) \\ 
f_{x,2} \leftarrow \min(g_0+f_{v,2},g_2+f_{v,0}) \\ 
f_{x,3} \leftarrow \min(g_0+f_{v,3},g_1+f_{v,2},g_2+f_{v,1},g_3+f_{v,0})
$$

按照 dp 状态的定义即可理解上述方程。

另外要考虑 $x$ 子树中的黑点的数量的奇偶性考虑自己连向父节点的边的贡献。具体的，如果这条边的边权是 $w$，如果 $x$ 子树内有偶数个黑点，则 $f_{x,1},f_{x,2}$ 均要加上 $w$，否则 $f_{x,0},f_{x,3}$ 均要加上 $w$。

如果钦定 $1$ 号点为树根。最终的答案就是 $\min(f_{1,0},f_{1,3})$。

至于奇数个黑点的情况，可以多染白一个点以使黑点数量变回偶数。具体的，可以对于一个点开 $6$ 种不同的状态，分别表示：没有对点染色/染黑了一个点/染白了一个点/染黑了一个点且染白了一个点/染白了两个点/染黑了一个点且染白了两个点。大力分讨并对这个状态做转移即可。具体的，如果 $f_{x,(0/1/2/3/4/5)}$ 分别表示没有对点染色/染黑了一个点/染白了一个点/染黑了一个点且染白了一个点/染白了两个点/染黑了一个点且染白了两个点，则转移如下：

$$
f_{x,0} \leftarrow g_0 + f_{v,0} \\
f_{x,1} \leftarrow \min(g_0+f_{v,1},g_1+f_{v,0}) \\ 
f_{x,2} \leftarrow \min(g_0+f_{v,2},g_2+f_{v,0}) \\ 
f_{x,3} \leftarrow \min(g_0+f_{v,3},g_1+f_{v,2},g_2+f_{v,1},g_3+f_{v,0}) \\ 
f_{x,4} \leftarrow \min(g_0+f_{v,4},g_1+f_{v,1},g_4+f_{v,0}) \\ 
f_{x,5} \leftarrow \min(g_{0}+f_{v,5},g_{1} + f_{v,4},g_2+f_{v,3},g_3+f_{v,2},g_4+f_{v,1},g_5+f_{v,0})
$$

转移很冗长，其实按照背包的方式理解还算好理解的。答案即为 $\min(f_{1,2},f_{1,5})$。

代码实现可能与上述讲解略有不同。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 1000010
#define INF 0x3f3f3f3f3f3f3f3fll
#define lowbit(x) (x&-x)
#define pii pair<ll,ll>
#define cpx complex<double>
#define poly vector<ll>
namespace graph{int head[N],nxt[N<<1],to[N<<1],cnt_edge;ll w[N<<1];
    void connect(int x,int y,ll we){
        ++cnt_edge,nxt[cnt_edge] = head[x],to[cnt_edge] = y,head[x] = cnt_edge,w[cnt_edge] = we;
    }
}using namespace graph;
int n,a[N],cnt[N],all;// 0 为白点，1 为黑点
ll f[N][6];// 无操作，少 1 白，少 1 黑，少 2 黑，少 1 黑 1 白，少 2 黑 1 白
void dfs(int x,int dad,ll wer){cnt[x] = a[x];
    bool flag = 0;
    ll g[6] = {0,(!a[x]?0:INF),(a[x]?0:INF),INF,INF,INF};
    for(int i = 0;i < 6;++i)f[x][i] = g[i];
    for(int edg = head[x];edg;edg = nxt[edg]){int v = to[edg];if(v == dad)continue;ll nwe = w[edg];
        dfs(v,x,nwe);cnt[x] += cnt[v];
        f[x][0] = g[0] + f[v][0];
        f[x][1] = min(g[0] + f[v][1],g[1] + f[v][0]);
        f[x][2] = min(g[0] + f[v][2],g[2] + f[v][0]);
        f[x][3] = min({g[0] + f[v][3],g[2] + f[v][2],g[3] + f[v][0]});
        f[x][4] = min({g[0] + f[v][4],g[1] + f[v][2],g[2] + f[v][1],g[4] + f[v][0]});
        f[x][5] = min({g[0] + f[v][5],g[5] + f[v][0],
            g[1] + f[v][3],g[3] + f[v][1],
            g[4] + f[v][2],g[2] + f[v][4]
        });
        for(int i = 0;i < 6;++i)g[i] = f[x][i];
    }
    if(cnt[x] & 1){
        f[x][0] += wer,f[x][3] += wer,f[x][4] += wer;
    }else{
        f[x][1] += wer,f[x][2] += wer,f[x][5] += wer;
    }
    // printf("dad = %d x = %d cnt = %d wer = %lld",dad,x,cnt[x],wer);
    // for(int i = 0;i < 6;++i)printf("[%lld]",f[x][i]);printf("\n");
}
// 主函数
int main(){
    // freopen("match1.in","r",stdin),freopen("test.out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;for(int i = 1;i <= n;++i)cin >> a[i],all += a[i];
    for(int i = 1;i < n;++i){
        int x,y;ll w;cin >> x >> y >> w;connect(x,y,w),connect(y,x,w);
    }
    
    dfs(1,0,0);
    // printf("all = %d\n",all);
    if(all & 1)cout << min(f[1][2],f[1][5]);
    else cout << min(f[1][0],f[1][4]);
    // cout << flush,system("pause");
    return 0;
}
/*
237219526835222
*/
```
