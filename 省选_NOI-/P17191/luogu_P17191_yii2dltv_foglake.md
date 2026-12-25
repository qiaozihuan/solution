## 题意简述
一张地图上有两只虫和一个人，每回合人先动，可选择攻击（使一只虫的 HP 减一）或移动。然后虫动（在人旁边能攻击，能攻击就攻击，否则靠近人一格，两虫重合时虫攻击仅记一点伤害），计算最速获胜回合数或输出无解。

## Sol
题目较为复杂。但数据范围给的很小，可以直接搜索。

虽然不知道裸记搜能不能过（能过的话有点好笑了）。但加个最优化剪枝就能过了。

先根据虫的行动逻辑搜索求出所有情况下虫移动的方向 $tow_{(i,j),(k,l)}$，即虫在 $(i,j)$，兵在 $(k,l)$ 时虫的移动方向。

然后按题意模拟：先枚举兵的行动方式，再模拟虫的行动逻辑（利用曼哈顿距离判断虫在不在兵附近，然后判一下虫位置是否重合）。

坑点总结：

 - 判断虫的行动时记得用新的兵位置。
 - 死虫要判断。
 - **多测**。

主要还是考码力。

## Code
说实话代码有点长，所以压行压的有点严重。

```cpp
#include <bits/stdc++.h>
using namespace std;
char Map[5][5];
int tow[5][5][5][5], d[5][5], mov[6][2] = {{0, -1}, {-1, 0}, {0, 1}, {1, 0}, {0, 0}, {0, 0}};// tow:从一个点到另一个点应该怎么走；mov[4/5]:攻击虫
struct Unit {int x, y, hp;};//一个单位的信息（位置，HP）
struct Status {Unit b1, b2, s;};（一个状态）
unordered_set <long long> vis;
queue <pair<Status, int> > q;
int ans = 1e9;
int Dis(pair<int, int> A, pair <int, int> B) {return abs(A.first - B.first) + abs(A.second - B.second);}
void Bug_turn(Unit &ns, Unit &nb1, Unit &nb2) {//虫的行动逻辑较为复杂，单独写一个函数
    Unit box1 = nb1, box2 = nb2;
    if (nb1.x >= 0) {
        if (Dis({ns.x, ns.y}, {nb1.x, nb1.y}) == 1) ns.hp--;
        else nb1.x += mov[tow[box1.x][box1.y][ns.x][ns.y]][0], nb1.y += mov[tow[box1.x][box1.y][ns.x][ns.y]][1];//不要直接查询 tow[nb1][ns] 的值不然 y 的值可能错误更新
    }
    if (nb2.x >= 0) {
        if (Dis({ns.x, ns.y}, {nb2.x, nb2.y}) == 1) ns.hp -= (box1.x == box2.x and box1.y == box2.y) ? 0 : 1;//在一个位置的话让这次伤害无效，以此达到只算一次伤害的效果
        else nb2.x += mov[tow[box2.x][box2.y][ns.x][ns.y]][0], nb2.y += mov[tow[box2.x][box2.y][ns.x][ns.y]][1];
    }
}
void BFS(Status s) {
    q.push({s, 0});
    while (!q.empty()) {
        Status p = q.front().first;
        int t = q.front().second;
        long long st = p.b1.x + p.b1.y * 5ll + p.b1.hp * 25ll + p.b2.x * 2500ll + p.b2.y * 12500ll + p.b2.hp * 62500ll + p.s.x * 6250000ll + p.s.y * 31250000ll + p.s.hp * 156250000ll;//这一坨是把一个状态映射成一个整数，因为自定义结构体不自带哈希，不能直接声明 unordered_set <Status>。
        q.pop();
        if (t + p.b1.hp + p.b2.hp >= min(ans, 35) or p.s.hp < 1 or vis.count(st)) continue;
        vis.insert(st);
        Unit ns, nb1, nb2;
        for (int i = 0; i < 6; i++) {
            ns = {p.s.x + mov[i][0], p.s.y + mov[i][1], p.s.hp}, nb1 = p.b1, nb2 = p.b2;
            if (ns.x < 0 or ns.y < 0 or ns.x > 4 or ns.y > 4 or Map[ns.x][ns.y] == '1' or (ns.x == nb1.x and ns.y == nb1.y) or (ns.x == nb2.x and ns.y == nb2.y)) continue;
            if (p.b1.hp < 1 and p.b2.hp < 1) return ans = t, void();
            if (i == 4) {//不必担心鞭尸，这一定不优
                nb1.hp--;
                if (nb1.hp < 1) nb1 = {-1, -1, 0};
            }
            if (i == 5) {
                nb2.hp--;
                if (nb2.hp < 1) nb2 = {-1, -1 ,0};
            }
            Bug_turn(ns, nb1, nb2);
            q.push({{nb1, nb2, ns}, t + 1});
        }
    }
}
void Computow(int sx, int sy) {// DFS 计算 tow
    memset(d, 0x3f, sizeof d);
    for (int i = 0; i < 5; i++)
        for (int j = 0; j < 5; j++)
            tow[sx][sy][i][j] = 4;
    queue <array<int, 4> > q;
    q.push({sx, sy, 0, 4});
    while (!q.empty()) {
        int x = q.front()[0], y = q.front()[1], dis = q.front()[2], t = q.front()[3];
        q.pop();
        if (dis >= d[x][y]) continue;
        d[x][y] = dis, tow[sx][sy][x][y] = t;
        for (int i = 0; i < 4; i++) {
            int nx = x + mov[i][0], ny = y + mov[i][1];
            if (nx < 0 or ny < 0 or nx > 4 or ny > 4 or Map[nx][ny] == '1') continue;
            q.push({nx, ny, dis + 1, (x == sx and y == sy) ? i : t});
        }
    }
}
int main() {
    while (scanf("%s", Map[0]) != EOF) {
        ans = 1e9;
        vis.clear();
        Status s;
        for (int i = 1; i < 5; i++) scanf("%s", Map[i]);
        for (int i = 0; i < 5; i++)
            for (int j = 0; j < 5; j++) {
                if (Map[i][j] == 'z') s.b1.x = i, s.b1.y = j;
                if (Map[i][j] == 'Z') s.b2.x = i, s.b2.y = j;
                if (Map[i][j] == 'M') s.s.x = i, s.s.y = j;
            }
        scanf("%d%d", &s.s.hp, &s.b1.hp);
        s.b2.hp = s.b1.hp;
        for (int i = 0; i < 5; i++)
            for (int j = 0; j < 5; j++)
                if (Map[i][j] != '1') Computow(i, j);
        BFS(s);
        if (ans == 1e9) puts("LOSE");
        else printf("WIN\n%d\n", ans);
        while (!q.empty()) q.pop();
    }
    return 0;
}
```
