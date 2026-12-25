我们发现走到白点后会随机传送到任何一个白点，所以走进任何一个白点后的步数期望都相同，记为 $f$。我们发现对于一个点 $u$，我们可能会尝试直接走一条全是黑点的路径到终点，也可能觉得这样走太慢并走进最近的一个白点随机跳。我们把所有白点的集合 $S$ 划分为采取第一种策略的 $S_1$ 和第二种策略的 $S_2$，记 $u$ 除 $u$ 外不经过白点到达终点的最短距离为 $dis1_u$，到达一个白点并且不能停在原地不动的最小距离为 $dis2_u$，就有
$$
f = \frac{\sum_{u \in S_1}dis1_u + \sum_{u \in S_2} f + dis2_u}{|S|}
$$
即
$$
(|S| - |S_2|)f = \sum_{u \in S_1}dis1_u + \sum_{u \in S_2} dis2_u
$$
我们期望恰当地划分 $S_1$ 和 $S_2$ 使得 $f$ 最小。考虑枚举 $|S_2|$，左边的系数就确定了，于是就是要求选出 $|S_2|$ 个 $u$ 的贡献为 $dis2_u$，剩下的贡献为 $dis1_u$。先默认所有的贡献都取 $dis1_u$，再选 $dis2_u - dis1_u$ 前 $|S_2|$ 小的放到 $S_2$ 中即可。

答案即为 $\min\{dis1_{(1, 1)}, dis2_{(1, 1)} + f\}$。时间复杂度 $\mathcal{O}(\sum nm\log nm)$。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 1e3 + 10;
const int dx[4] = {0, 0, 1, -1}, dy[4] = {1, -1, 0, 0};

int t, n, m;
char s[maxn][maxn];
int dis1[maxn][maxn], dis2[maxn][maxn];
queue<pair<int, int> > q;
vector<int> val;

int main(){
    scanf("%d", &t);
    while (t--){
        scanf("%d %d", &n, &m), val.clear();
        for (int i = 1; i <= n; i++){
            for (int j = 1; j <= m; j++){
                dis1[i][j] = dis2[i][j] = 1e9;
            }
        }
        for (int i = 1; i <= n; i++){
            scanf("%s", s[i] + 1);
            for (int j = 1; j <= m; j++){
                if (s[i][j] == 'B'){
                    for (int k = 0; k < 4; k++){
                        const int gx = i + dx[k], gy = j + dy[k];
                        min(gx, gy) && gx <= n && gy <= m && (q.push(make_pair(gx, gy)), dis2[gx][gy] = 1);
                    }
                }
            }
        }
        while (!q.empty()){
            const int x = q.front().first, y = q.front().second;
            q.pop();
            for (int i = 0; i < 4; i++){
                const int gx = x + dx[i], gy = y + dy[i];
                min(gx, gy) && gx <= n && gy <= m && dis2[gx][gy] > dis2[x][y] + 1 && (q.push(make_pair(gx, gy)), dis2[gx][gy] = dis2[x][y] + 1);
            }
        }
        q.push(make_pair(n, m)), dis1[n][m] = 0;
        while (!q.empty()){
            const int x = q.front().first, y = q.front().second;
            q.pop();
            for (int i = 0; i < 4; i++){
                const int gx = x + dx[i], gy = y + dy[i];
                min(gx, gy) && gx <= n && gy <= m && s[x][y] == 'C' && dis1[gx][gy] > dis1[x][y] + 1 && (q.push(make_pair(gx, gy)), dis1[gx][gy] = dis1[x][y] + 1);
            }
        }
        long long sum = 0, cnt = 0;
        for (int i = 1; i <= n; i++){
            for (int j = 1; j <= m; j++){
                s[i][j] == 'B' && (val.push_back(dis2[i][j] - dis1[i][j]), sum += dis1[i][j], cnt++);
            }
        }
        if (!cnt){
            printf("%d/1\n", dis1[1][1]);
            continue;
        }
        pair<long long, int> f = make_pair(sum, cnt);
        sort(val.begin(), val.end()), sum += val[0];
        for (long long i = 1; i <= val.size(); sum += val[i++]){
            f.first * (cnt - i) > sum * f.second && (f = make_pair(sum, cnt - i), 1538);
        }
        f.first += f.second * dis2[1][1], f.first > (long long)dis1[1][1] * f.second && (f = make_pair(dis1[1][1], 1), 1538);
        const int d = __gcd(f.first, (long long)f.second);
        printf("%lld/%d\n", f.first / d, f.second / d);
    }

return 0;
}
```
