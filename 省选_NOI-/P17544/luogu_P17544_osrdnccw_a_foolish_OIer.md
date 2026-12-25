草，想了一万年的 $O(nV^2)$ 但是 $O(nV^3)$ 可过？

把所有物品分成四类：谁也不选，只第一个人选，只第二个人选，全选。

对于全选的物品可以把这些物品放在开头，谁也不选的放在末尾即可。

记两个人分别剩下 $P,Q$ 单位的钱，此时我们发现如果某一个人想选的物品是当前的第一个时，我们希望另一个人不选这个。为了不让另一个人选，考虑把价值最大的放在第一个，于是对于这些物品按照 $c_i$ 从大到小排序取一定不劣，如果这都无法做到说明这种方法不合法。

现在的物品序列按照 $c_i$ 从大到小排序，此时可以直接背包解决。注意 dp 的时候要先把两个人都取的部分拿出来，记 $f_{p,i,j,k}$ 表示对于前 $p$ 个物品，两人都取的余额还有 $i$ 单位，两个人个人的分别剩下 $j,k$ 单位的最大价值。

转移是平凡的：

- $f_{p,i,j,k} \gets f_{p-1,i+c_p,j,k} + x_p+y_p$
- $k<c_p$，$f_{p,i,j,k} \gets f_{p-1,i,j+c_p,k}+x_p$
- $j<c_p$，$f_{p,i,j,k} \gets f_{p-1,i,j,k+c_p}+y_p$

答案就是 $\max\{ f_{n,0,i,j} \}$，共同部分一定要取完不然可能不合法，时间复杂度 $O(nV^3)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
mt19937 Rand(665431);
#define int long long
#define endl '\n'
#define pii pair<int,int>
#define fi first
#define se second

const int N = 210;
const int inf = 1e12;

int n,A,B;
int c[N],x[N],y[N],iid[N];
int f[2][N][N][N];

void remax (int &x,int y){ if (x < y) x = y; }
bool cmp (int x,int y){ return c[x] > c[y]; }
void solve(){
    cin >> n >> A >> B;
    for (int i = 1 ; i <= n ; i++) cin >> c[i] >> x[i] >> y[i],iid[i] = i;
    sort(iid + 1,iid + n + 1,cmp);
    for (int t = 0 ; t < 2 ; t++)
        for (int i = 0 ; i <= 205 ; i++)
            for (int j = 0 ; j <= 205 ; j++)
                for (int k = 0 ; k <= 205 ; k++)
                    f[t][i][j][k] = -inf;
    for (int i = 0 ; i <= min(A,B) ; i++) f[0][i][A - i][B - i] = 0;
    for (int pos = 1 ; pos <= n ; pos++){
        int cur = (pos & 1),pre = (cur ^ 1),id = iid[pos];
        for (int i = 0 ; i <= min(A,B) ; i++){
            for (int j = 0 ; i + j <= A ; j++){
                for (int k = 0 ; i + k <= B ; k++){
                    f[cur][i][j][k] = f[pre][i][j][k];
                    if (i + c[id] <= min(A,B)) remax(f[cur][i][j][k],f[pre][i + c[id]][j][k] + x[id] + y[id]);
                    if (j + c[id] <= A && k < c[id]) remax(f[cur][i][j][k],f[pre][i][j + c[id]][k] + x[id]);
                    if (k + c[id] <= B && j < c[id]) remax(f[cur][i][j][k],f[pre][i][j][k + c[id]] + y[id]);
                }
            }
        }
    }
    int ans = 0;
    for (int j = 0 ; j <= A ; j++)
        for (int k = 0 ; k <= B ; k++)
            remax(ans,f[n & 1][0][j][k]);
    cout << ans << endl;
}
signed main(){
    #ifndef ONLINE_JUDGE
        freopen("test.in","r",stdin);
        freopen("test.out","w",stdout);
    #endif
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    int T = 1; //cin >> T;
    while (T--) solve();
    return 0;
}
```
