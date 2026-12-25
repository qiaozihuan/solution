我们首先想到从小到大枚举一个值 $x$ 并有 $a_{pos} = x$，尝试将它移到 $a_x$ 上，显然有 $a_{pos} = x$。考虑选取 $x$ 或 $x + 1$ 中与 $pos$ 奇偶性不同的一个作为 $l$，并使 $r = n$，不难发现这样就可以让 $pos$ 到 $x$ 之间的距离减少一半，所以单个 $x$ 只需要 $\mathcal{O}(\log n)$ 次操作，操作次数是 $\mathcal{O}(n\log n)$ 的。

考虑数据随机生成的子任务，发现操作次数期望是 $\mathcal{O}(\sum_{i = 1}^{n} \log i)$ 的，仍然是 $\mathcal{O}(n\log n)$，但是 $\mathcal{O}(\sum_{i = 1}^{n}\log n - \log i)$ 是 $\mathcal{O}(n)$ 的，这就很好。我们发现如果考虑还原操作，即每次让一个位置到左侧的距离乘二，将其移动到右侧，那你的操作次数期望就是这样的。具体地，我们选取长度为偶数的 $[l, r]$，做一次逆操作就可以把 $a_{mid}$ 弄到 $a_r$ 去，每次使 $mid = x$ 即可。

如果数据不随机，随便操作几次就可以让操作次数接近期望了。

操作次数的式子证明考虑
$$
\int _{0}^{n} (\log n - \log x)\mathrm{d}x = (x\log n - x\log x + x)\Big|_{0}^{n} = n
$$

时间复杂度 $\mathcal{O}(n^2)$。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 3000 + 10;

mt19937 rnd(time(0));

int n;
int buf[maxn], a[maxn], tmp[maxn];
vector<pair<int, int> > res;

inline void calc(int l, int r){
    res.push_back(make_pair(l, r)), memcpy(tmp, a, sizeof(a));
    const int len = r - l + 1 >> 1;
    for (int i = 1; i <= len; i++){
        a[l + (i << 1) - 1] = tmp[l + i - 1];
    }
    for (int i = 1; i <= len; i++){
        a[l + (i << 1) - 2] = tmp[l + len + i - 1];
    }
}

int main(){
    scanf("%d", &n);
    for (int i = 1; i <= n; i++){
        scanf("%d", &buf[i]), a[buf[i]] = i;
    }
    for (int i = 1; i <= 3; i++){
        const int l = rnd() % (n - min(10, n - 1)) + 1;
        calc(l, l + min(10, n - 1));
    }
    for (int i = n; i; i--){
        int pos = 0;
        for (;a[pos] != i; pos++);
        while (pos < i + 1 >> 1){
            calc(1, pos << 1), pos <<= 1;
        }
        if (pos < i){
            calc(pos - (i - pos) + 1, i);
        }
    }
    printf("%d\n", res.size());
    for (int i = res.size() - 1; ~i; i--){
        printf("%d %d\n", res[i].first, res[i].second);
    }

return 0;
}
```
