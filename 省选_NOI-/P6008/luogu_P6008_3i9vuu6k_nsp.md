这道题就是 dsu + dp。

---

考虑从下往上维护每个块，称一个块的高度为这个块内高度最高的格的高度。

从下往上从左到右扫描每个空白格，如果一个空白格的左侧也是空白格，则它们属于一个块，如果一个空白格的下面也是空白格，它们也属于一个块。考虑通过 dsu 实现块的合并操作，定义一个块的 $f$ 为这个块除了全涂水以外有多少种涂水方案，因此对于这个块，其真正的方案数为 $f+1$ 。

考虑块 $x,y$ 合并，设 $x$ 为两个块中比较靠右上的块，如果 $x,y$ 两块高度相同则更新 $f_x$ 为 $f_xf_y$ ，因为在全涂水时 $x$ 块和 $y$ 块必然都涂满了水，否则更新为 $f_x(f_y+1)$ ，因为 $y$ 块填满水时 $x$ 块不一定填满了水。

跑完之后把所有块的 $(f+1)$ 乘起来就行了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 1010
#define M 1000010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
const ll mod = 1000000007;

char mp[N][N];
int bel[N][N];
pii to[M];
int dad[M],len;
ll f[M];// 对于第 i 个连通块，它（除了全涂 1）有多少种方案
inline int create(){++len;dad[len] = len;f[len] = 1;return len;}
int find(const int &x){if(dad[x] == x)return x;return dad[x] = find(dad[x]);}
inline void merge(int x,int y){
    x = find(x),y = find(y);
    if(x == y)return ;
    int xs = to[x].first,ys = to[y].first;
    dad[x] = y,f[y] = f[y] * (f[x]+(xs != ys)) % mod;
}


// 主函数
int main(){
    register ll ans = 1;register int n,m;
    scanf("%d%d",&n,&m);
    for(register int i = 1;i <= n;++i)scanf("%s",mp[i]+1);
    // 从下往上数
    for(register int i = n;i >= 1;--i){
        for(register int j = 1;j <= m;++j){
            if(mp[i][j] == '#')continue;
            if(mp[i][j-1] == '.')bel[i][j] = bel[i][j-1];
            else bel[i][j] = create(),to[bel[i][j]] = make_pair(i,j);

            if(mp[i+1][j] == '.')merge(bel[i+1][j],bel[i][j]);
        }
    }
    for(register int i = 1;i <= len;++i){
        if(dad[i] != i)continue;
        ans = (ans * (f[i]+1)) % mod;
    }
    printf("%lld",ans);
    return 0;
}
```
