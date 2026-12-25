记给定的三个矩形为 $A$、$B$ 和 $C$，考虑 $C$ 最上面有 `*` 的行最左侧的 `*`，如果它来自于 $A$ 最上面有 `*` 的行最左侧的 `*`，那么 $A$ 和 $C$ 的位置关系就已经确定，异或一下后与 $B$ 比较一下即可。`*` 来自于 $B$ 的情况是类似的。如果二者都不满足，那么 $A$ 与 $B$ 最上面有 `*` 的行最左侧的 `*` 都不可能贡献到 $C$ 其他位置的 `*` 上，于是这两个只能重合，这样 $A$ 和 $B$ 的位置关系就确定了，异或一下与 $C$ 比较一下即可。时间复杂度 $\mathcal{O}(nm)$。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 1000 + 10;

struct{
    int n, m, movx, movy, pos;
    char s[maxn << 1][maxn << 1];
    inline void del(){
        movx = movy = 0, pos = 1;
        for (;movx < n; movx++){
            bool fl = false;
            for (int j = 1; j <= m; j++){
                fl |= s[movx + 1][j];
            }
            if (fl){
                break;
            }
        }
        for (;movy < m; movy++){
            bool fl = false;
            for (int j = 1; j <= n; j++){
                fl |= s[j][movy + 1];
            }
            if (fl){
                break;
            }
        }
        n -= movx, m -= movy;
        for (int i = 1; i <= n; i++){
            for (int j = 1; j <= m; j++){
                s[i][j] = s[i + movx][j + movy];
            }
        }
        for (;n; n--){
            bool fl = false;
            for (int j = 1; j <= m; j++){
                fl |= s[n][j];
            }
            if (fl){
                break;
            }
        }
        for (;m; m--){
            bool fl = false;
            for (int j = 1; j <= n; j++){
                fl |= s[j][m];
            }
            if (fl){
                break;
            }
        }
        for (;pos <= m && !s[1][pos]; pos++);
    }
} a[3], tmp;

inline void modi(int x, int y){
    for (int i = 1; i <= a[x].n; i++){
        for (int j = 1; j <= a[x].m; j++){
            tmp.s[i][j + max(0, y)] ^= a[x].s[i][j];
        }
    }
}

inline bool check(int x){
    bool res = a[x].n == tmp.n && a[x].m == tmp.m;
    for (int i = 1; i <= tmp.n; i++){
        for (int j = 1; j <= tmp.m; j++){
            res &= a[x].s[i][j] == tmp.s[i][j];
        }
    }
    return res;
}

int main(){
    for (int o = 0; o < 3; o++){
        scanf("%d %d", &a[o].n, &a[o].m);
        for (int i = 1; i <= a[o].n; i++){
            scanf("%s", a[o].s[i] + 1);
            for (int j = 1; j <= a[o].m; j++){
                a[o].s[i][j] = a[o].s[i][j] == '*';
            }
        }
        a[o].del();
    }
    int mov = a[0].pos - a[1].pos;
    tmp.n = a[0].n + a[1].n, tmp.m = a[0].m + a[1].m, modi(0, -mov), modi(1, mov), tmp.del();
    if (check(2)){
        return printf("YES\n%d %d\n", a[0].movy - a[1].movy + mov, a[0].movx - a[1].movx), 0;
    }
    if (a[2].n){
        tmp.n = a[0].n + a[2].n, tmp.m = a[0].m + a[2].m, mem(tmp.s, 0), mov = a[0].pos - a[2].pos, modi(0, -mov), modi(2, mov), tmp.del();
        if (check(1)){
            return printf("YES\n%d %d\n", a[0].movy - max(0, -mov) + tmp.movy - a[1].movy, a[0].movx + tmp.movx - a[1].movx), 0;
        }
        tmp.n = a[1].n + a[2].n, tmp.m = a[1].m + a[2].m, mem(tmp.s, 0), mov = a[1].pos - a[2].pos, modi(1, -mov), modi(2, mov), tmp.del();
        if (check(0)){
            return printf("YES\n%d %d\n", a[0].movy + max(0, -mov) - tmp.movy - a[1].movy, a[0].movx - tmp.movx - a[1].movx), 0;
        }
    }
    printf("NO");

return 0;
}
```
