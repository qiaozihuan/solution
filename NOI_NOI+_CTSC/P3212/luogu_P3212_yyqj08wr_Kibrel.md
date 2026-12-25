显然啊，$n \le 20$ 可以直接随机化。

单次迭代次数不多的话，我们直接使用爬山算法就好了。

### 估价函数

先把类型 $1$ 的任务归类入 $A$ 数组，再把类型 $2$ 的任务归类进 $B$ 数组，类型 $3$ 爱去哪去哪，随机。

有一个显然的贪心是我先把 $A$ 类的东西都忙完然后与此同时把 $B$ 类的东西进行操作，且把 $B$ 类的穿插进 $A$ 类里，或者先忙 $B$ 类并反过来。

我们注意到这两个方案的最大值大概是最优解，因为我们至少有一种方案是不用考虑 $A/B$ 数组的后续加工的。

**大概**正确是因为类型 $3$ 是随机分配的，不过由于在海量的随机化迭代搜索下这个错误率可以忽略。

这道题的数据想卡起来是很难的，我用一个长度 $40$ 的随机化搜索是可以过对拍的，但是那版代码是 70pts。

参数的话单次迭代 $500$ 次实测可以拿到绿 100pts。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace OI {

// #define int long long
#define endl "\n"

int n;

struct task {
    int t, a, b;
} tasks[25];

int opt[25];

random_device rd;
mt19937 gen(rd());

inline int randint(int l, int r) {
    uniform_int_distribution<> dis(l, r);
    return dis(gen);
}

inline double random() {
    return randint(0, 10000) * 1.0 / 10000;
}


inline int calc() {
    vector<int> A, B;
    for (int i = 1; i <= n; i++) {
        int o = opt[i];
        if (tasks[o].t == 1)
            A.push_back(o);
        else if (tasks[o].t == 2)
            B.push_back(o);
        else {
            if (randint(0, 1))
                A.push_back(o);
            else
                B.push_back(o);
        }
    }
    
    int ans1 = 0, ans2 = 0;

    {
        int At = 0, Bt = 0;
        for (int a : A) {
            At += tasks[a].a;
        }
        for (int b : B) {
            Bt += tasks[b].b;
            if (At > Bt)
                At += tasks[b].a;
            else
                At = Bt + tasks[b].a;
        }
        ans1 = max(At, Bt);
    }

    {
        int At = 0, Bt = 0;
        for (int b : B) {
            Bt += tasks[b].b;
        }
        for (int a : A) {
            At += tasks[a].a;
            if (Bt > At)
                Bt += tasks[a].b;
            else
                Bt = At + tasks[a].b;
        }
        ans2 = max(At, Bt);
    }

    return max(ans1, ans2);
}

int globAns = INT_MAX;

constexpr int maxTries = 500;
void MC() {
    int ans = calc();
    for (int tries = 1; tries <= maxTries; tries++) {
        int u = randint(1, n), v = randint(1, n);
        while (u == v)
            u = randint(1, n), v = randint(1, n);
        swap(opt[u], opt[v]);
        int nowAns = calc();
        int delta = ans - nowAns;
        ans = nowAns;
        if (delta < 0)
            swap(opt[u], opt[v]),
            ans += delta;
    }
    globAns = min(ans, globAns);
}

void main() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> tasks[i].t
            >> tasks[i].a
            >> tasks[i].b;
    }
    for (int i = 1; i <= n; i++)
        opt[i] = i;
    while (clock() * 1.0 / CLOCKS_PER_SEC < 0.99) {
        random_shuffle(opt + 1, opt + 1 + n);
        MC();
    }
    cout << globAns << endl;
}

#undef int
#undef endl

}

int main() {
    cin.tie(0), cout.tie(0);
    ios::sync_with_stdio(0);

    OI::main();

    return 0;
}
```
