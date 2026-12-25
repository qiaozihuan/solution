以下认为该地图是一个 $n$ 行 $m+1$ 列的网格，由于每个点最多连接一座桥，可以发现每一列中不同的桥不会互相影响（即不会有某条路径经过同一列的多座桥）但处理难度较大。因此考虑离线之后将有多座桥的列拆成多列（使得每列仅有一座桥）并离散化。

考虑分块，设总共有 $k$ 座桥，即离散化后有 $k$ 列，则以 $k^{\frac{1}{2}}$ 列为一块，容易发现每一块涉及的行只有 $O(k^{\frac{1}{2}})$ 级别。未涉及的行不与任何桥连接，因此不会改变路径所在行，可以特殊处理。在每次新增一座桥时重新计算从每一行进入块内，对应走到的终点。查询则只需要每一块依次查表模拟这一过程。时间复杂度 $O((n+m+k) \times k^{\frac{1}{2}})$。

具体实现上，由于本题能接受 $k^{\frac{3}{2}}$ 空间，可以对每一块，记录涉及到的行即其在块内离散化后的编号，重构与询问的过程均可以直接查表求解（以下代码中 bs 用于存涉及的行编号，使用 bitset 仅为省空间）。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,op[105000],a[105000],b[105000],cnt[105000];
int B,Bl[405],Br[405],Bcnt,Binv[405][805],Bid[405][105000],Bres[405][805],val[105000][2];//{pos,time}
bitset<105000> bs[405];
void remake(int x,int t) {
    for (int i=1;i<=Binv[x][0];i++) Bres[x][i]=i;
    for (int i=Bl[x];i<=Br[x];i++) {
        if (val[i][1]>t) continue;
        swap(Bres[x][Bid[x][val[i][0]]],Bres[x][Bid[x][val[i][0]]+1]);
    }
    for (int i=1;i<=Binv[x][0];i++) Bres[0][Bres[x][i]]=i;
    for (int i=1;i<=Binv[x][0];i++) Bres[x][i]=Bres[0][i];
}
int main() {
    scanf("%d%d%d",&n,&m,&q);
    for (int i=1;i<=q;i++) {
        scanf("%d",&op[i]);
        if (op[i]==1) {
            scanf("%d%d",&a[i],&b[i]);
            cnt[b[i]]++;
        } else scanf("%d",&a[i]);
    }
    for (int i=1;i<=m;i++) cnt[i]+=cnt[i-1];
    m=cnt[m];
    for (int i=q;i>=1;i--) {
        if (op[i]==1) {
            b[i]=cnt[b[i]]--;
            val[b[i]][0]=a[i];val[b[i]][1]=i;
        }
    }
    B=sqrt(m);
    for (int i=1;i<=m;i+=B) {
        Bl[(i+B-1)/B]=i;Br[(i+B-1)/B]=min(i+B-1,m);Bcnt=(i+B-1)/B;
    }
    for (int i=1;i<=Bcnt;i++) {
        for (int j=Bl[i];j<=Br[i];j++) {
            bs[i][val[j][0]]=bs[i][val[j][0]+1]=1;
        }
        for (int j=1;j<=n;j++) {
            if (bs[i][j]) {
                Binv[i][++Binv[i][0]]=j;
                Bid[i][j]=Binv[i][0];
                Bres[i][Binv[i][0]]=Binv[i][0];
            }
        }
    }
    for (int i=1;i<=q;i++) {
        if (op[i]==1) {
            remake((b[i]+B-1)/B,i);
            int id=(b[i]+B-1)/B;
        } else {
            int x=a[i];
            for (int j=1;j<=Bcnt;j++) if (Bid[j][x]) x=Binv[j][Bres[j][Bid[j][x]]];
            printf("%d\n",x);
        }
    }
    return 0;
}

```
