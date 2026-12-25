# 题解（码风良好）

~~有看不懂的欢迎评论。~~

## 题目简述
管道中有 $n$ 个彩色小球排成一列，每次只能取出管道**最左端或者最右端**的球，放入杯子。杯子相当于栈：放入球后，若杯顶相邻两球颜色相同，则这一对球立刻消失。

将管道内所有球全部取出后，需要求出两个答案：
1. 杯子中剩余球数量的最小值。
2. 在保证剩余球数量最小的前提下，杯子需要的最小容量（操作过程中杯子同时存放球数的峰值）。

$1 \le n \le 50$。

## 题意分析
操作限制：只能从序列两端取球。
杯子是栈式消除模型，同色相邻则即时抵消。
本题为双目标最优化：**优先最小化最终剩余球数，在此基础上最小化过程容量峰值**。

### 状态定义
设状态 $(x,y)$：已经取走左侧 $x$ 个球、右侧 $y$ 个球，管道剩余球为 $a_{x+1},a_{x+2},\dots,a_{n-y}$。

- $f_{x,y} = \text{pair}(res,peak)$。

- $res$：该状态下取完剩余所有球，杯子剩余球的最小数量。

- $peak$：该最小剩余方案对应的杯子容量峰值最小值。

- $g_{x,y,u,v}$
  从状态 $(x,y)$ 连续取球至状态 $(u,v)$，这一段操作过程杯子栈深度的峰值。

## 转移推导
### 四维 DP $g_{x,y,u,v}$
$len = (u-x)+(v-y)$ 为本段一共取出的球数量。
当 $len$ 为偶数时，才存在整段完全抵消的可能性：
1. 若本段取出的第一个球与最后一个球颜色相同，可配对消除，从内层子状态转移更新峰值。
2. 枚举中间断点，将本段拆分为前后两段操作，取两段峰值的最大值更新答案。
若 $len$ 为奇数，整段无法全部抵消，不参与该DP的有效更新。

### 二维 DP $f_{x,y}$
基础转移：当前状态可以取左端点或者右端点，剩余球数 $+1$，峰值 $+1$。
$$
f_{x,y}=\min(f_{x+1,y} , f_{x,y+1})
$$
同时可以枚举断点 $(u,v)$：一次性连续取一批球从 $(x,y)$ 到达 $(u,v)$，本段峰值为 $g_{x,y,u,v}$，之后继续处理 $f_{u,v}$。
总剩余球数为 $f_{u,v}.first$，总峰值为 $\max(g_{x,y,u,v}, f_{u,v}.second)$。
按双目标规则比较，保留最优方案。

答案为 $f_{0,0}$，代表初始状态，左右都没有取球。

## C++ 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define space putchar(' ')
#define endl putchar('\n')
const int INF=0x3f3f3f3f3f3f3f3f;
const int N=55;

int n,a[N];
int g[N][N][N][N];
pair<int,int> f[N][N];

inline int read() {
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9') {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9') {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

inline void write(int x) {
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}

signed main() {
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    n=read();
    for(int i=1;i<=n;++i) a[i]=read();
    for(int len=1;len<=n;++len)
        for(int x=0;x+len<=n;++x)
            for(int y=0;y+x+len<=n;++y)
                for(int z=0;z<=len;++z) {
                    int u=x+z,v=y+len-z,best=INF;
                    if(!(len&1)) {
                        for(int st=0;st<2;++st)
                            for(int ed=0;ed<2;++ed) {
                                int nx=x+(st==0),ny=y+(st==1);
                                int nu=u-(ed==0),nv=v-(ed==1);
                                if(nx>nu||ny>nv) continue;
                                int pre=(st==0?a[x+1]:a[n-y]);
                                int las=(ed==0?a[u]:a[n-v+1]);
                                if(pre==las&&g[nx][ny][nu][nv]!=INF)
                                    best=min(best,max(2ll,1+g[nx][ny][nu][nv]));
                            }
                        for(int p=x;p<=u&&best>2;++p)
                            for(int q=y+((p-x)&1);q<=v;q+=2) {
                                if((p==x&&q==y)||(p==u&&q==v)) continue;
                                best=min(best,max(g[x][y][p][q],g[p][q][u][v]));
                            }
                    }
                    g[x][y][u][v]=best;
                }
    for(int len=1;len<=n;++len)
        for(int x=0;x+len<=n;++x) {
            int y=n-x-len;
            auto best=min(f[x+1][y],f[x][y+1]);
            best.first++,best.second++;
            for(int u=x;u+y<=n;++u)
                for(int v=y+((u-x)&1);v+u<=n;v+=2) {
                    if(u==x&&v==y) continue;
                    int cost=g[x][y][u][v];
                    if(cost<INF)
                        best=min(best,{f[u][v].first,max(cost,f[u][v].second)});
                }
            f[x][y]=best;
        }
    write(f[0][0].first);space;write(f[0][0].second);
    return 0;
}
```
