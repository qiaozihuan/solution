显然可以转化为最短路模型。

为了方便处理，可以交换每组询问的 $(x,y)$，则 $u$ 向 $v$ 有连边当且仅当 $u$ 存在某一维大于 $v$ 的对应维度，即 $v$ 在 $a_i$ 的某个前缀。

直接用bfs/dfs最短路显然不可做，观察发现，除最后一步外，其余每一步必定走向能走到的**某一维度**最大的结点，否则显然不优。因此考虑倍增求出从每个结点出发，$2^k$ 步能走到的每一维度最大的结点，按 $k$ 从小到大可以在 $O(nm^2\log{n})$ 的复杂度预处理（具体而言，考虑第 $2^{k-1}$ 步的中转点，根据前述结论，中转点只有 $m$ 个不同选项。因此倍增求每一项仅需枚举 $m$ 步）。

每次询问特判 $x$ 向 $y$ 有连边（此时答案为 $1$），其余情况可以同样倍增完成。定义**好点**为向 $y$ 有连边的点，每次只需要按类似预处理的方法合并，并检验当前走完 $2^k$ 步后的 $m$ 个可能达到的终点是否包含好点，若不包含则从原状态向后推 $2^k$ 步，最终一定停在好点的前一位，于是加 $2$ 即为答案。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,k,a[105000][5],b[105000][5],maxt[105000][5][5],c[105000][17][5];
int f[5],g[5],ans,q,x,y;
bool chk(int x,int y) {
    for (int i=0;i<m;i++) if (b[x][i]>b[y][i]) return true;
    return false;
}
int main() {
    scanf("%d%d",&n,&m);
    for (int i=0;i<m;i++) {
        for (int j=1;j<=n;j++) {
            scanf("%d",&a[j][i]);
            b[a[j][i]][i]=j;
        }
    }
    for (int j=0;j<m;j++) {
        for (int i=1;i<=n;i++) {
            for (int k=0;k<m;k++) {
                maxt[i][j][k]=max(maxt[i-1][j][k],b[a[i][j]][k]);
            }
        }
    }
    for (int i=1;i<=n;i++) {
        for (int k=0;k<m;k++) {
            for (int t=0;t<m;t++) c[i][0][k]=max(c[i][0][k],maxt[b[i][t]-1][t][k]);
        }
    }
    for (int j=1;j<17;j++) {
        for (int i=1;i<=n;i++) {
            for (int k=0;k<m;k++) {
                c[i][j][k]=c[i][j-1][k];
                for (int t=0;t<m;t++) {
                    c[i][j][k]=max(c[i][j][k],c[a[c[i][j-1][t]][t]][j-1][k]);
                }
            }
        }
    }
    scanf("%d",&q);
    for (int T=0;T<q;T++) {
        scanf("%d%d",&x,&y);
        swap(x,y);
        if (chk(x,y)) {
            printf("1\n");
            continue;
        }
        int ans=0;
        for (int t=0;t<m;t++) f[t]=b[x][t];
        for (int j=16;j>=0;j--) {
            for (int t=0;t<m;t++) g[t]=0;
            for (int k=0;k<m;k++) {
                for (int t=0;t<m;t++) {
                    g[k]=max(g[k],c[a[f[t]][t]][j][k]);
                }
            }
            bool flg=0;
            for (int k=0;k<m;k++) {
                if (chk(a[g[k]][k],y)) {
                    flg=1;
                }
            }
            if (!flg) {
                ans+=(1<<j);
                for (int k=0;k<m;k++) f[k]=g[k];
            }
        }
        if (ans>n) printf("-1\n");
        else printf("%d\n",ans+2);
    }
    return 0;
}

```
