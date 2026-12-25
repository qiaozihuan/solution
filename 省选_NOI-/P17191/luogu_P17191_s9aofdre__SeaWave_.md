# [ICPC 2017 Hong Kong R] Marine 题解

这是蒟蒻第一次写题解 awa，重现赛靠这题暂时摆脱了队伍负贡献的地位 qwq。

## Description

在 $5\times 5$ 的网格上，控制一个机枪兵（初始生命值 $m$）击杀两只跳虫（初始生命值均为 $z$）。每回合顺序：

1. 对于机枪兵，可选择向上下左右移动一格，或向任意一只存活的跳虫射击（不移动），射击使目标生命值 $-1$。
2. 对于跳虫，所有存活跳虫同时移动。若跳虫与机枪兵相邻即曼哈顿距离为 $1$，则对机枪兵造成 $1$ 点伤害）；否则，按照 **左、上、右、下** 的优先级沿最短路径向机枪兵移动一步。
3. 若两只跳虫均死亡则获胜；若机枪兵生命值 $\le 0$ 或回合数超过 $34$ 则失败。

问能否获胜，若能则输出**最少回合数**。

## Solution

### 状态表示

根据题意，在网格中，我们不难列出如下状态：

$$(p,\ b_1,\ b_2,\ h_1,\ h_2)$$

其中 $p$ 为机枪兵位置，$b_1,b_2$ 为两只跳虫位置（死亡时置为 $0$），$h_1,h_2$ 为两只跳虫剩余生命值。

但现在又冒出了一个问题：**如何在 BFS 中高效地存储和判重？**

最直接的想法是用一个五维数组 `vis[p][b1][b2][h1][h2]`，但五个维度大小至少为 $25 \times 25 \times 25 \times 35 \times 35 \approx 1900$ 万，~~这显然不是人能写出来的~~，且这使多层 BFS 轮转时拷贝不便。当然还有一种办法是写哈希，但是哈希有可能起冲突，被读者 pass 了（~~其实是笔者不会~~）。

那么笔者就拿出了她之前写工程用的位压缩：

由于位置、生命值的有效范围都小于 $32$，故每个变量恰好只需要 $\log_2{32} = 5$ 个二进制位就可以完整表示。那么五个变量恰好能用一个 `int` 类型的变量存储。于是我们能得出以下压缩的方式：

$$ \text{code} = p + b_1 \cdot 2^5 + b_2 \cdot 2^{10} + h_1 \cdot 2^{15} + h_2 \cdot 2^{20} $$

对应地，可以得出解压缩的方式，详见代码实现。

### 剪枝

我们从可行性剪枝和最优性剪枝入手考虑。

对于可行性剪枝，若当前两只跳虫剩余生命值之和大于剩余回合数（即 $h_1 + h_2 > 34 - \text{turn}$），则即使每回合都射击也无法在时限内击杀，直接剪枝。

对于最优性剪枝，用 `vis[turn][state]` 记录在第 `turn` 回合达到该状态时的最大机枪兵生命值。因为相同状态下，生命值越高越优，所以我们保留最大值即可。

### 模拟

从当前状态扩展出下一回合所有可能状态：

对于机枪兵的行动，机枪兵可以向四个方向移动：需目标格可通行，且不能与存活跳虫同格。除移动外，机枪兵射击第一只跳虫或射击第二只跳虫（前提是虫子活着），总计 6 种可能。

对于跳虫的行动，就以机枪兵新位置为源点，对全图做一次 BFS 求边权为 1 的最短路。

1. 若跳虫与机枪兵曼哈顿距离为 $1$，则它不移动，并标记为攻击。
2. 否则，检查四个邻居，沿最短路走一步。

对于结算答案，首先统计攻击的跳虫数量。

1. 若两只跳虫攻击且位于同一格，则只造成 $1$ 点伤害。
2. 否则每只攻击各造成 $1$ 点伤害。

再将机枪兵生命值减去伤害，若生命值小于等于 0 则该状态无效。

最后，若产生的新状态在下一层的最大 HP 小于当前 HP，则更新并入队。

### 终止条件

当某一层扩展出两只跳虫均死亡的状态时，当前回合数 $+1$ 即为最少回合数，输出 `WIN` 和该回合数。若遍历结束后仍无解，则输出 `LOSE`。

## 复杂度分析

不难发现是 BFS 的层数 $T \le 34$。而每层的状态数 $S \le 25^3 = 15625$，由于剪枝对程序运行的影响，效率难以准确分析，实际应小于此。又有每一次 BFS 扩展，共 25 个点。那么总体复杂度就是 $O(T \times S \times 25)$，可以通过。


::::success[Code]
```cpp
#include <bits/stdc++.h>
#define inf 0x3f3f3f3f

using namespace std;

const int MAXX = 34;
const int N = 25;

int dr[] = {0, -1, 0, 1};
int dc[] = {-1, 0, 1, 0};
int dir[] = {0, 1, 2, 3};

int enc(int pp, int bp1, int bp2, int h1, int h2) {
  return pp | (bp1 << 5) | (bp2 << 10) | (h1 << 15) | (h2 << 20);
}

void dec(int key, int &pp, int &bp1, int &bp2, int &h1, int &h2) {
  pp = key & 31;
  bp1 = (key >> 5) & 31;
  bp2 = (key >> 10) & 31;
  h1 = (key >> 15) & 31;
  h2 = (key >> 20) & 31;
}

int main() {
  string s;
  vector < string> mp;
  auto init = [&] () -> bool {
    for (int i = 0; i < 5; ++i)
      mp[i].clear();
    for (int i = 0; i < 5; ++i) {
      getline(cin, s);
      if (!s.empty() && s.back() == '\r')
        s.pop_back();
      mp.push_back(s);
    }
    if (!s.empty()) {
      s = "";
      return true;
    }
    else return false;
  };
  while (init()) {
    int m, z; cin >> m >> z;
    string tmp;
    getline(cin, tmp);
    bool cango[25];
    int ppos = -1, b1pos = -1, b2pos = -1;
    for (int i = 0; i < 5; ++i) {
      for (int j = 0; j < 5; ++j) {
        char c = mp[i][j];
        int idx = i * 5 + j;
        cango[idx] = (c != '1');
        if (c == 'M') ppos = idx;
        else if (c == 'Z') b1pos = idx;
        else if (c == 'z') b2pos = idx;
      }
    }
    bool cwin = false;
    int turns = -1;
    if (z * 2 <= MAXX) {
      int dis[25];
      auto dist = [&](int s) -> void {
        fill(dis, dis + 25, inf);
        deque < int> dq;
        dis[s] = 0;
        dq.push_back(s);
        while (!dq.empty()) {
          int u = dq.front();
          dq.pop_front();
          int ur = u / 5, uc = u % 5;
          for (int d = 0; d < 4; ++d) {
            int vr = ur + dr[d], vc = uc + dc[d];
            if (vr < 0 || vr >= 5 || vc < 0 || vc >= 5) continue;
            int v = vr * 5 + vc;
            if (!cango[v]) continue;
            if (dis[v] > dis[u] + 1) {
              dis[v] = dis[u] + 1;
              dq.push_back(v);
            }
          }
        }
      };
      vector < unordered_map < int, int> > vis(MAXX + 1);
      deque < pair < int, int> > q;
      int code = enc(ppos, b1pos, b2pos, z, z);
      vis[0][code] = m;
      q.emplace_back(code, m);
      for (int turn = 0; turn < MAXX && !cwin; ++turn) {
        deque < pair < int, int> > nxtq;
        while (!q.empty() && !cwin) {
          auto [st, php] = q.front();
          q.pop_front();
          if (php <= 0) continue;
          int curp, curb1, curb2, curh1, curh2;
          dec(st, curp, curb1, curb2, curh1, curh2);
          int alv1 = curh1 > 0 ? 1 : 0;
          int alv2 = curh2 > 0 ? 1 : 0;
          int rem = curh1 + curh2;
          if (rem > MAXX - turn) continue;
          int pr = curp / 5, pc = curp % 5;
          auto upd = [&] (int nxtp, int nxtb1, int nxtb2, int nxth1, int nxth2, int nxtphp) {
            if (nxtphp <= 0) return;
            if (nxth1 + nxth2 == 0) {
              cwin = true;
              turns = turn + 1;
              return;
            }
            dist(nxtp);
            bool hit1 = false, hit2 = false;
            int end1 = nxtb1, end2 = nxtb2;
            if (nxth1) {
              int br = nxtb1 / 5, bc = nxtb1 % 5;
              if (abs(br - nxtp / 5) + abs(bc - nxtp % 5) == 1)
                hit1 = true;
              else {
                int dcur = dis[nxtb1];
                if (dcur < inf) {
                  for (int k = 0; k < 4; ++k) {
                    int d = dir[k];
                    int vr = br + dr[d], vc = bc + dc[d];
                    if (vr < 0 || vr >= 5 || vc < 0 || vc >= 5) continue;
                    int np = vr * 5 + vc;
                    if (!cango[np]) continue;
                    if (dis[np] == dcur - 1) {
                      end1 = np;
                      break;
                    }
                  }
                }
              }
            }
            if (nxth2) {
              int br = nxtb2 / 5, bc = nxtb2 % 5;
              if (abs(br - nxtp / 5) + abs(bc - nxtp % 5) == 1)
                hit2 = true;
              else {
                int dcur = dis[nxtb2];
                if (dcur < inf) {
                  for (int k = 0; k < 4; ++k) {
                    int d = dir[k];
                    int vr = br + dr[d], vc = bc + dc[d];
                    if (vr < 0 || vr >= 5 || vc < 0 || vc >= 5) continue;
                    int np = vr * 5 + vc;
                    if (!cango[np]) continue;
                    if (dis[np] == dcur - 1) {
                      end2 = np;
                      break;
                    }
                  }
                }
              }
            }
            int lost = 0;
            if (hit1) ++lost;
            if (hit2) ++lost;
            if (hit1 && hit2 && nxth1 > 0 && nxth2 > 0 && nxtb1 == nxtb2)
              lost = 1;
            int php = nxtphp - lost;
            if (php <= 0) return;
            int nxts = enc(nxtp, end1, end2, nxth1, nxth2);
            auto it = vis[turn + 1].find(nxts);
            if (it == vis[turn + 1].end() || it -> second < php) {
              vis[turn + 1][nxts] = php;
              nxtq.emplace_back(nxts, php);
            }
          };
          for (int d = 0; d < 4 && !cwin; ++d) {
            int nr = pr + dr[d], nc = pc + dc[d];
            if (nr < 0 || nr >= 5 || nc < 0 || nc >= 5) continue;
            int np = nr * 5 + nc;
            if (!cango[np]) continue;
            if (alv1 && np == curb1) continue;
            if (alv2 && np == curb2) continue;
            upd(np, curb1, curb2, curh1, curh2, php);
          }
          if (cwin) break;
          if (alv1 && !cwin) {
            int nh1 = curh1 - 1, nb1 = curb1;
            if (nh1 <= 0) nh1 = 0, nb1 = 0;
            upd(curp, nb1, curb2, nh1, curh2, php);
          }
          if (alv2 && !cwin) {
            int nh2 = curh2 - 1, nb2 = curb2;
            if (nh2 <= 0) nh2 = 0, nb2 = 0;
            upd(curp, curb1, nb2, curh1, nh2, php);
          }
        }
        q.swap(nxtq);
      }
    }
    if (cwin) cout << "WIN\n" << turns << "\n";
    else cout << "LOSE\n";
  }
  return 0;
}
```
::::

本文使用人工智能润色和检查语法错误，保证本人贡献不小于人工智能。
