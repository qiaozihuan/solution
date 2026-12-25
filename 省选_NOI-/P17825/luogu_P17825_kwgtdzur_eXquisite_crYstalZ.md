大概是快速排序的思想？不过这里是排列所以基准线一定可以选到恰好一半。

定义两种操作：

- `stay(a, l, r)`：把堆 $a$ 顶部的，值域在 $[l, r]$ 范围内这些数排好，最后仍放在堆 $a$ 。
- `trans(a, b, l, r)`：把堆 $a$ 顶部的，值域在 $[l, r]$ 范围内这些数排好，最后放到另一堆 $b$。

对于操作 `stay`，将值域中小的一半和大的一半分别移动到另外两个堆的顶部，然后都 `trans` 回来；

对于操作 `trans`，将值域中小的一半移动到目标堆顶部并用 `stay` 排序，大的一半移动到辅助堆的顶部，然后将辅助堆 `trans` 到目标堆。特别地如果值域范围只有 $1$ 直接移动就行。

由于两种操作都只移动值域范围在 $[l, r]$ 的部分，同一层值域不相交，所以每一层操作次数都不超过 $n$。而分治树层数是 $\lceil \log_{2} n \rceil + 1$ 层，所以总操作次数不超过 $n\lceil \log_{2} n \rceil + n$，对于 $n=500$，总操作次数不超过 $500 \times 9 + 500=5000$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>

const int N = 510;
const int Q = 5010;

int n, M;
int s[4][N], top[4];

struct Operation{
    int a, b;
}ans[Q];

int cnt;

void move(int a, int b){
    s[b][++top[b]] = s[a][top[a]--];
    ans[++cnt] = {a, b};
}

void trans(int a, int b, int c, int l, int r);

// 将 a 顶部的 l~r 排好，仍放在 a 上
void stay(int a, int b, int c, int l, int r){
    if(l == r) return;
    int mid = l + r >> 1;
    int len = r - l + 1;
    for(int i = 1; i <= len; i++)
        if(s[a][top[a]] <= mid)
            move(a, b);
        else
            move(a, c);
    trans(b, a, c, l, mid);
    trans(c, a, b, mid + 1, r);
}

// 将 a 顶部的 l~r 排好，转移到 b 上
void trans(int a, int b, int c, int l, int r){
    if(l == r){
        move(a, b);
        return;
    }
    int mid = l + r >> 1;
    int len = r - l + 1;
    for(int i = 1; i <= len; i++)
        if(s[a][top[a]] <= mid)
            move(a, b);
        else
            move(a, c);
    stay(b, a, c, l, mid);
    trans(c, b, a, mid + 1, r);
}

int main(){
    scanf("%d%d", &n, &M);
    top[1] = n;
    for(int i = 1; i <= n; i++)
        scanf("%d", &s[1][i]);
    stay(1, 2, 3, 1, n);
    printf("%d\n", cnt);
    for(int i = 1; i <= cnt; i++)
        printf("%d %d\n", ans[i].a, ans[i].b);
    return 0;
}
```
