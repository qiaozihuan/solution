BT 主题模拟赛，背景还是 castorice，没场切挺伤心的。

## 思路

首先发现操作可逆，发现样例的 $b$ 是有序的，猜测一定存在方案使得将 $a, b$ 分别排序后合法（联考中有一个子任务提示了这一点），然后只需要将 $b$ 的操作序列翻转即可。

于是问题转换为如何构造一组方案使得一个数组有序。

考场只想到归并就坠机了，死因是不会合并。

看到数据 $n \le 4096$，欸，形如 $2^n$ 的形式，启示可以使用归并解决，设左右两个序列分别为 $l,r$，那么如何合并两个有序的数组呢？分讨一下三种情况：

- 值域不相交且 $l < r$

![](https://cdn.luogu.com.cn/upload/image_hosting/sdtux9ry.png)

不难发现不用合并。

- 值域不相交且 $l > r$

形如这样

![](https://cdn.luogu.com.cn/upload/image_hosting/fd5j14em.png)

此时只需要将两者分别翻转

![](https://cdn.luogu.com.cn/upload/image_hosting/14i4qgt9.png)

再整体翻转即可

![](https://cdn.luogu.com.cn/upload/image_hosting/103ir5h5.png)

- 两者值域相交

可能形似这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/8078wscn.png)

（橙点是实际值）

此时我们想要把较小的放左边，较大的放右边，就是想要这些数交换。

![](https://cdn.luogu.com.cn/upload/image_hosting/dsxh318a.png)

欸，发现了吗，这些数一定是 $l$ 的一段后缀或 $r$ 的一段前缀，且左右要交换的数一定相等！

这个直接用情况 $2$ 就解决了！

更改后如图

![](https://cdn.luogu.com.cn/upload/image_hosting/zavrbmbu.png)

此时虚线左边和右边就变成了两个子问题，这就是我们想要的，递归解决即可。

这样我们就做完了，次数大概在 $\mathcal{O}(n \log^2 n)$ 级别，感性理解一下：内外两层分治层数都是 $O(\log n)$ 的，每层的所有点都会被 $rev$ 一次，一层是 $\mathcal{O}(n)$ 的。

但是这么算出来是 $5 \times 10^5$ 的，看起来过不了，但是内层分治肯定跑不满，可以通过。

笔者去套了数据，最大的点用了 $2.8 \times 10^5$ 次，还是很极限的。

## code

代码真的很简单相信我。

```c++
#include <bits/stdc++.h>
using namespace std;
#define pii pair<int, int>
#define st first
#define nd second
#define mid (l + r >> 1)
const int N = 4100;
int n, a[N];
vector<pii> ans, tmp;
void rev(int l, int r) {//翻转区间
    for (int i = l, j = r; i < j; i ++, j --)
        ans.push_back({i, j}), swap(a[i], a[j]);
}
void merge(int l, int r) {//将区间 l, r 内的两个有序数组合并
    int w = l;
    while (w + 1 <= r && a[w] < a[w + 1])
        w ++;
    if (w == r)//情况1
        return;
    int num = w - l + 1, idx1 = l, idx2 = w + 1;
    while (num --) {//找到最小的 num 个数
        if (idx2 > r || a[idx1] <= a[idx2])
            idx1 ++;
        else
            idx2 ++;
    }
    rev(idx1, w), rev(w + 1, idx2 - 1), rev(idx1, idx2 - 1);//情况三的翻转，不难发现idx1,idx2-1的中点一定是w和w+1，所以是对的
    merge(l, w), merge(w + 1, r);//递归解决两个子区间
}//情况二即情况三中idx2 = r的情况，在此处被包含了
void solve(int l, int r) {//将l,r排序
    if (l == r)
        return;
    solve(l, mid);
    solve(mid + 1, r);
    merge(l, r);
}
int main() {
    // int t;
    // cin >> t;
    // while (t --) { 联考有多测
        ans.clear();
        cin >> n;
        for (int i = 1; i <= n; i ++)
            cin >> a[i];
        
            solve(1, n);
        tmp = ans;
        ans.clear();
        
        for (int i = 1; i <= n; i ++)
            cin >> a[i];
        solve(1, n);
        reverse(ans.begin(), ans.end());//将序列b翻转
        
        cout << (ans.size() + tmp.size()) << '\n';
        for (pii i : tmp)
            cout << i.st << ' ' << i.nd << '\n';
        for (pii i : ans)
            cout << i.st << ' ' << i.nd << '\n';
    // }
    return 0;
}
//组题人放4道紫玩*啊
```
