### 前言

提供一种思维和写法都很暴力的分块做法。

### 题目分析

显然我们可以得出两个结论：

- 操作 $2$ 对于答案的贡献为 $1$。
- 操作 $1$ 对于答案的贡献为上一个操作 $2$ 到当前位置的操作个数。

### 转换

因为刚开始我们有一对括号，我们可以理解成首位为一个 $2$ 操作。

我们定义从操作 $2$ 到下一个操作 $2$ 的**前一个位置**，这样一段区间，称之为“连续区间”，对于一个连续区间的答案，就是 $1 + 2 + 3 + \dots + len$。

例（连续的相同颜色的一段表示一段“连续区间”）：

第一段的价值为 $15$，第二段为 $6$，第三段为 $1$，那么这个区间的价值就是 $15 + 6 + 1 = 22$。

![](https://z1.ax1x.com/2023/11/08/pi1bzW9.png)

我们可以维护一个数组 $\operatorname{save}$，$\operatorname{save}(i) = \operatorname{save}(i - 1) + i$，方便求一段连续区间的答案。

对于操作 $3$，我们可以新建一个数组，来标记当前操作是否存在，前两个操作可以直接将当前位置存在信息修改为 $1$，操作 $3$ 则是找到目标位置，更新目标位置是否存在的信息，可以参考并查集路径压缩。

注意：操作 $3$ 的存在信息始终为 $0$，因为操作 $3$ 和我们统计答案无关。

### 题解

有了前面的思路，我们可以很容易求出一个区间的值。

对于操作 $1$ 和操作 $2$ 我们可以直接修改整块。

对于操作 $3$ 我们可以查询之后修改整块。

对于每次操作之后输出所有块合并的贡献。

我们将操作区间分块，每块存的信息如下：操作 $1$ 数量的前缀（$\operatorname{pre}$），操作 $1$ 数量的后缀（$\operatorname{suc}$），区间存在的操作数量（$\operatorname{size}$），区间去掉首半段和尾段的贡献（$\operatorname{val}$）。

黄色部分表示前缀，绿色部分表示后缀，红色部分表示区间去掉首半段和尾段的贡献。
![](https://z1.ax1x.com/2023/11/08/pi1qWOx.png)

我们该如何求两块合并呢？

- 注意我们每一块所拥有的信息：$\operatorname{pre}$，$\operatorname{suf}$，$\operatorname{size}$，$\operatorname{val}$，我们可以开一个变量 $\operatorname{cnt}$ 来维护距离上一个操作 $2$ 有多少个操作 $1$，开一个变量 $\operatorname{ans}$ 来记录答案；

- 若 $\operatorname{pre} = \operatorname{size}$，说明这一块全是操作 $1$，将 $\operatorname{cnt} = \operatorname{cnt} + \operatorname{size}$；

- 否则说明这个区间存在操作 $2$，那么将 $\operatorname{cnt}$ 增加 $\operatorname{pre}$，那么 $\operatorname{ans} = \operatorname{ans} + \operatorname{save}(cnt) + \operatorname{val}$，将 $\operatorname{cnt}$ 设为 $\operatorname{suf}$；

- 在最后 $\operatorname{ans} = \operatorname{ans} + \operatorname{save}(cnt)$。

对于每次操作，每个块长度是 $\sqrt{n}$，单次修改时间复杂度是 $\sqrt{n}$，一共有 $\sqrt{n}$ 块，查询时间复杂度也是 $\sqrt{n}$，总的时间复杂度就是 $n \sqrt{n}$。

因为修改的常数大于查询的常数，所以可以将块长调小。

那么对于前三个操作：
```cpp
if (opt[i] == 1) exist[i] = 1, update(i); 
if (opt[i] == 2) exist[i] = 1, update(i);
//若操作为1或2，将当前点设为存在，更新当前点所在块
if (opt[i] == 3) {
    cin >> change[i];
    change[i] = find(change[i]);
    exist[change[i]] ^= 1;
    update(change[i]);
}
若操作为3，将指向的点（祖先）更改存在信息，更新指向的点（祖先）所在的块
```
操作 $3$ 的查找代码：

```cpp
int find(int loc) {
    if (change[loc] == 0) return loc; 
    //若当前点没有往前找的点了，就返回当前下标
    else return change[loc] = find(change[loc]); 
    //否则往前找，参考并查集（路径压缩）
}
```

每次修改一个点更改整块的代码：

```cpp
void update(int loc) {
    node *item = &lazy[belong[loc]];
    //设置一个元素指向当前块
    int l = item -> l, r = item -> r;
    int cnt{}, first{}, end{};
    //first维护记录第一个2出现的位置，end记录最后一个2出现的位置

    item -> pre = item -> suf = item -> val = item -> size = 0;
    //初始化

    for (int i = l; i <= r; i++) {
        if (!exist[i]) continue;
        //若当前点不存在则跳过

        if (first == 0 && opt[i] == 2) first = i;
        //若没出现过2，当前点为2，则当前点为第一个2出现的位置
        if (opt[i] == 2) end = i, item -> suf = 0;
			//更新end，将suf重设为0
        if (first == 0 && opt[i] == 1) item -> pre++;
        //记录前缀1
        if (opt[i] == 1) item -> suf++;
        //记录后缀1
        item -> size++;
    }
    if (first == 0) item -> pre = item -> suf = item -> size;//特判未出现2的情况
    else {
        for (int i = first; i <= end; i++) {
            if (!exist[i]) continue;
            if (opt[i] == 1) cnt++;
            else item -> val += save[cnt], cnt = 1;
        }
        //记录删掉前半段和最后一段的答案
    }
}
```
查询所有块的贡献的代码：

```cpp
long long calc() {
    int cnt = 1;//初始为1，则开始有一个2操作
    long long ret{};
    for (int i = 1; i <= blockNum; i++) {
        cnt += lazy[i].pre;//加上前缀
        if (lazy[i].pre == lazy[i].size) continue;//若不存在2，跳过
        //下面为存在2操作：
        ret += save[cnt] + lazy[i].val;
        //计入答案
        cnt = lazy[i].suf + 1;
        //将cnt设成后缀 + 1，即211111...
    }
    ret += save[cnt];//最后更新
    return ret;
}
```

### 代码

```cpp
#include <bits/stdc++.h>

class cin {
public:
    cin operator>>(int &num) {
        num = 0;
        char c = getchar();
        long long f = 1;
        while (c < '0' || c > '9') {
            if (c == '-') f = -1;
            c = getchar();
        }
        while (c >= '0' && c <= '9') {
            num = num * 10 + (c ^ '0');
            c = getchar();
        }
        num *= f;
        return *this;
    }
} cin{};

class cout {
public:
    cout operator<<(long long num) {
        if (num < 0) {
            putchar('-');
            num = -num;
        }
        if (num >= 10) (*this) << (num / 10);
        putchar(num % 10 ^ '0');
        return *this;
    }

    cout operator<<(char c) {
        putchar(c);
        return *this;
    }
} cout{};

const int MAX = 2e5 + 5, MAX_BLOCK_LEN = 1000;

class node {
public:
    long long pre{}, suf{}, val{};
    int size{}, l{}, r{};
} lazy[MAX_BLOCK_LEN]{};

int n{}, x{};
long long save[MAX]{};
int opt[MAX]{}, change[MAX]{}, belong[MAX]{}, blockLen{}, blockNum{};
bool exist[MAX]{};

void init() {
    blockLen = 300;
    blockNum = n / blockLen;
    if (n % blockLen) blockNum++;
    for (int i = 1; i <= n; i++) save[i] += save[i - 1] + i, belong[i] = (i - 1) / blockLen + 1;
    for (int i = 1; i <= blockNum; i++) lazy[i].l = (i - 1) * blockLen + 1, lazy[i].r = i * blockLen;
    lazy[blockNum].r = n;
}

int find(int loc) {
    if (change[loc] == 0) return loc;
    else return change[loc] = find(change[loc]);
}

void update(int loc) {
    node *item = &lazy[belong[loc]];
    int l = item -> l, r = item -> r;
    int cnt{}, first{}, end{};

    item -> pre = item -> suf = item -> val = item -> size = 0;

    for (int i = l; i <= r; i++) {
        if (!exist[i]) continue;

        if (first == 0 && opt[i] == 2) first = i;
        if (opt[i] == 2) end = i, item -> suf = 0;

        if (first == 0 && opt[i] == 1) item -> pre++;
        if (opt[i] == 1) item -> suf++;
		item -> size++;
    }
    if (first == 0) item -> pre = item -> suf = item -> size;
    else {
        for (int i = first; i <= end; i++) {
            if (!exist[i]) continue;
            if (opt[i] == 1) cnt++;
            else item -> val += save[cnt], cnt = 1;
        }
    }
}

long long calc() {
    int cnt = 1;
    long long ret{};
    for (int i = 1; i <= blockNum; i++) {
        cnt += lazy[i].pre;
        if (lazy[i].pre == lazy[i].size) continue;
        ret += save[cnt] + lazy[i].val;
        cnt = lazy[i].suf + 1;
    }
    ret += save[cnt];
    return ret;
}

signed main() {
    cin >> n;
    init();
    for (int i = 1; i <= n; i++) {
        cin >> opt[i];
        if (opt[i] == 1) exist[i] = 1, update(i);
        if (opt[i] == 2) exist[i] = 1, update(i);
        if (opt[i] == 3) {
            cin >> change[i];
            change[i] = find(change[i]);
            exist[change[i]] ^= 1;
            update(change[i]);
        }
        cout << calc() << '\n';
    }
}
```
