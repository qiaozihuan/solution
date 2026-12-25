## 0. 前置条件
阅读此题解前，请确保你已经通过 [P3372 【模板】线段树 1](https://www.luogu.com.cn/problem/P3372)。  
本题解将会使用权值线段树求解。~~其实是因为蒟蒻不会写平衡树~~  
以下是本题解代码所用到的头文件、常量和宏定义。
```C++
#include <bits/stdc++.h>
#define endl "\n"
#define mid ((l + r) >> 1)
#define ls (pos << 1)
#define rs (pos << 1 | 1)
using namespace std;
const int N = 1e5 + 200;
```
## 1. 题目描述
给出 $n$ 次操作。
您需要动态地维护一个可重集合 $M$，并且提供以下操作：
1. 向 $M$ 中插入一个数 $x$。
2. 从 $M$ 中删除一个数 $x$（若有多个相同的数，应只删除一个）。
3. 查询 $M$ 中有多少个数比 $x$ 小，并且将得到的答案加一。
4. 查询如果将 $M$ 从小到大排列后，排名位于第 $x$ 位的数。
5. 查询 $M$ 中 $x$ 的前驱（前驱定义为小于 $x$，且最大的数）。
6. 查询 $M$ 中 $x$ 的后继（后继定义为大于 $x$，且最小的数）。

$1 \le n \le 10^5, |x| \le 10^7$。
## 2. 权值线段树的概念与性质
权值线段树本质上仍然是一棵线段树，不过其维护的并非给定的数列，而是一个桶。  
线段树的叶子结点表示的是**集合中此节点对应值的数的个数**。
## 3. 权值线段树的建立与修改
对于绝大部分用权值线段树维护的桶，初始值均置为 $0$，无需建树。  
由于权值线段树一般只实现单点修改，因此无需 `push_down()` 函数和 `Lazy-Tag`，致使其修改操作较为简单。  
以下是实现操作 $1 \sim 2$ 的函数。
```C++
int t[N << 2];
int n;
void pushup(int pos) { t[pos] = t[ls] + t[rs]; }
void update(int type, int x, int l, int r, int pos) {
  if (l == x && l == r) {
    if (type == 1) {
      t[pos]++;
    } else if (type == 2) {
      t[pos]--;
    }
    t[pos] = max(0, t[pos]);
    return;
  }
  if (x <= mid) {
    update(type, x, l, mid, ls);
  } else {
    update(type, x, mid + 1, r, rs);
  }
  pushup(pos);
}
```
## 4. 查询前缀和
操作 $3$ 即查询桶的前缀和。线段树板子，不再赘述。
```C++
int query(int st, int ed, int l, int r, int pos) {
  if (st <= l && r <= ed) {
    return t[pos];
  }
  int res = 0;
  if (st <= mid) {
    res += query(st, ed, l, mid, ls);
  }
  if (mid + 1 <= ed) {
    res += query(st, ed, mid + 1, r, rs);
  }
  return res;
}
```
## 5. 查询排名
对于操作 $4$，我们可以这样考虑：对于一个父节点，
 - 如果它的左孩子的权值 $\ge$ 给定的排名，说明要查询的元素位于左子树中，递归进入。
 - 反之说明要查询的元素位于右子树中，此时排名**应减去左子树的权值**，再递归进入右子树。
```C++
int getrank(int x, int l, int r, int pos) {
  if (l == r) {
    return l;
  }
  if (x <= t[ls]) {
    return getrank(x, l, mid, ls);
  } else {
    return getrank(x - t[ls], mid + 1, r, rs);
  }
}
```
## 6. 查询前驱与后继
**这里是难点。**
由题意得 $p$ 是 $x$ 的前驱，当且仅当：
 - $p < x$。
 - $p$ 的权值非 $0$。
 - $\forall k \in (p, x)$，$k$ 的权值均为 $0$。

由贪心思想可得，要查询一个数的前驱，应优先查询**右子树**是否存在此数的前驱。此时找到的数显然可以满足第 $3$ 个性质。  
当我们找到的叶子结点不满足以上要求时返回 $0$ 表示无解。  
**当右子树无解时，再寻找左子树。**  
求后继的代码与查询前驱的代码类似，不再赘述。
```C++
int findlower(int x, int l, int r, int pos) {
  if (l == r) {
    return (l < x && t[pos] != 0) ? l : 0;
  }
  int res = 0;
  if (mid + 1 < x && t[rs] != 0) {
    res = findlower(x, mid + 1, r, rs);
  }
  if (res != 0) {
    return res;
  }
  return findlower(x, l, mid, ls);
}
int findupper(int x, int l, int r, int pos) {
  if (l == r) {
    return (l > x && t[pos] != 0) ? l : 0;
  }
  int res = 0;
  if (mid > x && t[ls] != 0) {
    res = findupper(x, l, mid, ls);
  }
  if (res != 0) {
    return res;
  }
  return findupper(x, mid + 1, r, rs);
}
```
## 7. 离散化
注意到 $x$ 的值域较大且可能存在负数，考虑离散化后再处理。  
先存储各个询问的内容，离散化结束后再一一处理。  
以下是几个注意事项。  
1. 对于操作 $4$，不应将 $x$ 的值存入离散化数组。实测可能出现一些奇怪的问题。
2. 离散化数组中应加入两个大于值域范围的哨兵（此处取 $-2 \times 10^7$ 和 $2 \times 10^7$）。
3. 离散化数组的下标**应从 $1$ 开始**。我也不知道这是为什么，但是不这样就会错。~~可能是我太弱的原因吧。~~
```C++
vector<int> Z;
int OP[N], X[N];
int bns(int x) { return lower_bound(Z.begin(), Z.end(), x) - Z.begin() + 1; }
signed main() {
  ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; ++i) {
    cin >> OP[i] >> X[i];
    if (OP[i] != 4) Z.push_back(X[i]);
  }
  Z.push_back(-2e7);
  Z.push_back(2e7);
  sort(Z.begin(), Z.end());
  Z.erase(unique(Z.begin(), Z.end()), Z.end());
  int m = Z.size();
  for (int i = 1; i <= n; i++) {
    int op = OP[i], x = X[i];
    if (op == 1 || op == 2) {
      update(op, bns(x), 1, m, 1);
    } else if (op == 3) {
      cout << query(1, bns(x) - 1, 1, m, 1) + 1 << endl;
    } else if (op == 4) {
      cout << Z[getrank(x, 1, m, 1) - 1] << endl;
    } else if (op == 5) {
      cout << Z[findlower(bns(x), 1, m, 1) - 1] << endl;
    } else if (op == 6) {
      cout << Z[findupper(bns(x), 1, m, 1) - 1] << endl;
    }
  }
  return 0;
}
```
## 8. 合并后代码
```C++
/*
书本试卷堆积的角落里
找到没贴邮票泛黄的信
不禁幻想回到那个雨季
说出 反复练习 却没说的话语
—— 鸽稀拉 《回信》

In the corner where books and test papers are piled up
Found a yellowed letter without a stamp
I can't help but fantasize about returning to that rainy season
"Saying words that have been repeatedly practiced but not spoken"
- Reply (by Gexila)
*/
#include <bits/stdc++.h>
#define endl "\n"
#define mid ((l + r) >> 1)
#define ls (pos << 1)
#define rs (pos << 1 | 1)
using namespace std;
const int N = 1e5 + 200;
int t[N << 2];
int n;
vector<int> Z;
int OP[N], X[N];
int bns(int x) { return lower_bound(Z.begin(), Z.end(), x) - Z.begin() + 1; }
void pushup(int pos) { t[pos] = t[ls] + t[rs]; }
void update(int type, int x, int l, int r, int pos) {
  if (l == x && l == r) {
    if (type == 1) {
      t[pos]++;
    } else if (type == 2) {
      t[pos]--;
    }
    t[pos] = max(0, t[pos]);
    return;
  }
  if (x <= mid) {
    update(type, x, l, mid, ls);
  } else {
    update(type, x, mid + 1, r, rs);
  }
  pushup(pos);
}
int query(int st, int ed, int l, int r, int pos) {
  if (st <= l && r <= ed) {
    return t[pos];
  }
  int res = 0;
  if (st <= mid) {
    res += query(st, ed, l, mid, ls);
  }
  if (mid + 1 <= ed) {
    res += query(st, ed, mid + 1, r, rs);
  }
  return res;
}
int getrank(int x, int l, int r, int pos) {
  if (l == r) {
    return l;
  }
  if (x <= t[ls]) {
    return getrank(x, l, mid, ls);
  } else {
    return getrank(x - t[ls], mid + 1, r, rs);
  }
}
int findlower(int x, int l, int r, int pos) {
  if (l == r) {
    return (l < x && t[pos] != 0) ? l : 0;
  }
  int res = 0;
  if (mid + 1 < x && t[rs] != 0) {
    res = findlower(x, mid + 1, r, rs);
  }
  if (res != 0) {
    return res;
  }
  return findlower(x, l, mid, ls);
}
int findupper(int x, int l, int r, int pos) {
  if (l == r) {
    return (l > x && t[pos] != 0) ? l : 0;
  }
  int res = 0;
  if (mid > x && t[ls] != 0) {
    res = findupper(x, l, mid, ls);
  }
  if (res != 0) {
    return res;
  }
  return findupper(x, mid + 1, r, rs);
}
signed main() {
  ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; ++i) {
    cin >> OP[i] >> X[i];
    if (OP[i] != 4) Z.push_back(X[i]);
  }
  Z.push_back(-2e7);
  Z.push_back(2e7);
  sort(Z.begin(), Z.end());
  Z.erase(unique(Z.begin(), Z.end()), Z.end());
  int m = Z.size();
  for (int i = 1; i <= n; i++) {
    int op = OP[i], x = X[i];
    if (op == 1 || op == 2) {
      update(op, bns(x), 1, m, 1);
    } else if (op == 3) {
      cout << query(1, bns(x) - 1, 1, m, 1) + 1 << endl;
    } else if (op == 4) {
      cout << Z[getrank(x, 1, m, 1) - 1] << endl;
    } else if (op == 5) {
      cout << Z[findlower(bns(x), 1, m, 1) - 1] << endl;
    } else if (op == 6) {
      cout << Z[findupper(bns(x), 1, m, 1) - 1] << endl;
    }
  }
  return 0;
}
/*
By Terminal_P  >_P
Copyright 2025. All Rights Reserved.
Luogu: Terminal_P
Bilibili: Terminal_P
Netease Music: Terminal_P
QQ ID: 2705680938
QQ Group ID: 945817959
Nice to meet you.
*/
```
[AC 记录 #R214860234](https://www.luogu.com.cn/record/214860234)   
若有不妥请在下面指出，谢谢各位！
