### 思路

首先容易得出一个朴素 DP：$f_{i,j,k,l,x,y}$ 表示考虑到第 $i$ 步，在图上的三维坐标为 $(j,k,l)$，指数为 $x,y$ 是否可行，复杂度 $O(n^4p^2)$，考虑优化。

先考虑坐标系，注意到每次三维都有增量，说明这个坐标系冗余很大。将三维坐标系折叠为二维，于是原图上走法一一对应新图上向上、左上、右、右下、下、右走。

然后考虑缩小在坐标上的枚举范围。对于一条跨度很大的路径，可以任意调换上面的每一步减小它的跨度。考虑随机打乱点的顺序，于是一条合法路径在图上相当于随机游走，与原点的切比雪夫距离期望为 $O(\sqrt n)$，其中 $n$ 为步数，于是复杂度降至 $O(n^2p^2)$。

但是卡常，注意到 $y$ 这一维的转移其实是按位或上一个循环移位，可以 bitset 优化，做完了。

### 代码

```cpp
const ll N = 105, B = 15, nv = B << 1, M = 35;
ll n, P, id[N], a[N][6], b[N][6], to[N][N];
bitset<N> f[M][M][N], g[M][M][N];
#define rep(S,x) (S<<x)|(S>>P-x)
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> P;
    for (ll i = 0; i < P; i++)
        for (ll j = 0; j < P; j++)
            to[i][j] = (i + j) % P;
    for (ll i = 1; i <= n; i++) {
        id[i] = i;
        for (ll j = 0; j < 6; j++)
            cin >> a[i][j] >> b[i][j];
    }
    mt19937 rd(time(0));
    shuffle(id + 1, id + n + 1, rd);
    f[B][B][0][0] = 1;
    for (ll i = 1; i <= n; i++) {
		memcpy(g, f, sizeof g);
		memset(f, 0, sizeof f);
        ll a1[6], b1[6];
        for (ll j = 0; j < 6; j++)
            a1[j] = a[id[i]][j], b1[j] = b[id[i]][j];
        for (ll j = 0; j <= nv; j++) {
            for (ll k = 0; k <= nv; k++) {
                for (ll l = 0; l < P; l++) {
                    if (k < nv)
                        f[j][k + 1][to[l][a1[0]]] |= rep(g[j][k][l], b1[0]);
                    if (j < nv && k < nv)
                        f[j + 1][k + 1][to[l][a1[1]]] |= rep(g[j][k][l], b1[1]);
                    if (j < nv)
                        f[j + 1][k][to[l][a1[2]]] |= rep(g[j][k][l], b1[2]);
                    if (k)
                        f[j][k - 1][to[l][a1[3]]] |= rep(g[j][k][l], b1[3]);
                    if (j && k)
                        f[j - 1][k - 1][to[l][a1[4]]] |= rep(g[j][k][l], b1[4]);
                    if (j)
                        f[j - 1][k][to[l][a1[5]]] |= rep(g[j][k][l], b1[5]);
                }
            }
        }
    }
    ll x, y;
    cin >> x >> y;
    cout << (f[B][B][x][y] ? "Chaotic Evil\n" : "Not a true problem setter\n");
    return 0;
}
```
