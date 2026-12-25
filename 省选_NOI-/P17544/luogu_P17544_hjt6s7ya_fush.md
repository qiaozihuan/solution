先不考虑两个人都拿的情况，那么可以直接将物品按价格从大到小排，然后类似做背包即可，时间复杂度 $O(nW^2)$。

考虑有两个人都拿，我们分一部分钱当做共同的部分，用来买两个人都要的，然后就可以 DP 了。

```c++
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define FL(a,b,c) for(int a=(b),a##end=(c);a<=a##end;++a)
#define FR(a,b,c) for(int a=(b),a##end=(c);a>=a##end;--a)
#define lowbit(x) ((x)&-(x))
#define eb emplace_back
#define sz(x) (int)((x).size())
#define ALL(x) (x).begin(),(x).end()
#define ll long long
#define vt vector
#define fr first
#define se second
bool IOS=(cin.tie(0)->sync_with_stdio(0),0);
// #define LOCAL "greedy"
#ifdef LOCAL
bool IOS1=(freopen(LOCAL".in", "r", stdin),1);
bool IOS2=(freopen(LOCAL".out", "w", stdout),1);
#endif
#define mmt(x, y) memset(x, y, sizeof(x))
#define PII pair<int, int>
#define max(a, b)({auto f7r=(a);auto j3h=(b);f7r<j3h?j3h:f7r;})
#define cmax(a, b)({auto j3h=(b);(j3h>a)&&(a=j3h,1);})
#define min(a, b)({auto f7r=(a);auto j3h=(b);f7r>j3h?j3h:f7r;})
#define cmin(a, b)({auto j3h=(b);(j3h<a)&&(a=j3h,1);})
constexpr int N = 120 + 10;
int n, A, B, o;
ll f[2][N][N][N], c, u, v, ans;
struct D{int c, u, v;}a[210];
int32_t main(){
    read(n, A, B), o = 0;
    FL(i, 0, 120)FL(j, 0, 120)FL(k, 0, 120)f[0][i][j][k] = f[1][i][j][k] = -1e18;
    FL(i, 0, min(A, B))f[0][i][A - i][B - i] = 0;
    FL(i, 1, n)read(a[i].c, a[i].u, a[i].v);
    sort(a + 1, a + 1 + n, [](D&a, D&b){return a.c > b.c;});
    FL(fjfj, 1, n){
        c = a[fjfj].c, u = a[fjfj].u, v = a[fjfj].v, o ^= 1;
        FL(w, 0, min(A, B))FL(i, 0, A)FL(j, 0, B)if(f[!o][w][i][j] >= 0){
            f[o][w][i][j] = f[!o][w][i][j];
            if(c <= w)cmax(f[o][w - c][i][j], f[!o][w][i][j] + u + v);
            if(c <= i && c > j)cmax(f[o][w][i - c][j], f[!o][w][i][j] + u);
            if(c <= j && c > i)cmax(f[o][w][i][j - c], f[!o][w][i][j] + v);
        }
        else f[o][w][i][j] = -1e18;
    }
    FL(w, 0, min(A, B))FL(i, 0, A)FL(j, 0, B)cmax(ans, f[o][0][i][j]);
    write(ans);
    return 0;
}

```
