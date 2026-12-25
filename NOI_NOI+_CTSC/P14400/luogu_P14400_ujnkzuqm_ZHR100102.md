[Blog](https://www.cnblogs.com/zhr0102/p/19749909)


首先断环为链是显然的。先考虑询问整个序列的情况，此时我们不关心序列中每个元素具体的位置，因此每次询问输出序列的最大值，然后将序列里的最大值去掉，将 $A$ 加入序列即可。可以用大根堆维护这个过程。

由整个序列放眼至序列内的子区间，容易发现仍然可以套用上述的维护方法，因此很自然地想到使用“分块”来描述这个结构。

对于区间修改，可以分两部分进行：

**Case 1：修改整块**

直接套用整区间的方法，用大根堆维护最大值即可。这部分的复杂度为 $O(\sqrt n \log n)$。

**Case 2：修改散块**

一个很大的问题在于，我们前面的刻画方式都是基于不考虑块内元素相对位置的。而如果要对散块进行修改，就必须要求出块的具体形态。这启示我们将先前对块造成修改的值全部存储起来，然后按照时间的先后顺序依次模拟操作。

但是这样的话复杂度就会爆掉，我们考虑观察修改操作的性质。从直观意义上观察，让元素 $A$ 对整个区间进行修改，相当于先找到第一个大于 $A$ 的数 $B$，令 $B$ 位置的值变为 $A$，然后再去找 $B$ 的后继（后继指的是后面第一个大于它的元素）。如此往复，每个元素都朝着它的后继移动。利用反证法容易证明只有发生交换的元素后继才会改变，所以每个修改的元素带来的影响是可叠加的、可交换顺序的。

根据这个性质，我们从小到大将修改的 $A$ 排序，然后从前到后扫散块，每次将最小的 $A$ 进行交换即可。这个可以额外使用一个小根堆维护。注意每次暴力重构散块后需要清空小根堆。

这部分的复杂度为 $O(\sqrt n\log n)$。

整体的时间复杂度为 $O(q\sqrt n \log n)$，时限 9s 给的很足，没卡常的情况下只跑了 3s。


```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 4e5 + 10, SQRT = 650;
int n, q, a[N], B;

struct Decompose{
    int Btot, bl[N], L[SQRT], R[SQRT];
    priority_queue<int> MXheap[SQRT];
    priority_queue<int, vector<int>, greater<int> > MNheap[SQRT];
    void build()
    {
        Btot = (n + B - 1) / B;
        for(int i = 1; i <= Btot; i++)
        {
            L[i] = (i - 1) * B + 1;
            R[i] = min(n, i * B);
            for(int j = L[i]; j <= R[i]; j++)
            {
                bl[j] = i;
                MXheap[i].push(a[j]);
            }
        }
    }
    void rebuild(int id)
    {
        if(MNheap[id].size() == 0) return;
        for(int i = L[id]; i <= R[id]; i++)
        {
            if(a[i] > MNheap[id].top())
            {
                MNheap[id].push(a[i]);
                a[i] = MNheap[id].top();
                MNheap[id].pop();
            }
        }
        while(!MNheap[id].empty()) MNheap[id].pop();
    }
    void reconstruct(int id)
    {
        while(!MNheap[id].empty()) MNheap[id].pop();
        while(!MXheap[id].empty()) MXheap[id].pop();
        for(int i = L[id]; i <= R[id]; i++)
            MXheap[id].push(a[i]);
    }
    int InBlock(int l, int r, int A)
    {
        rebuild(bl[l]);
        for(int i = l; i <= r; i++)
            if(a[i] > A)
                swap(a[i], A);        
        reconstruct(bl[l]);   
        return A;
    }
    int update(int l, int r, int A)
    {
        if(bl[l] == bl[r])
            return InBlock(l, r, A);
        // Rebuild L
        A = InBlock(l, R[bl[l]], A);
        // Whole Blocks
        for(int i = bl[l] + 1; i < bl[r]; i++)
        {
            if(MXheap[i].top() > A)
            {
                MXheap[i].push(A);
                MNheap[i].push(A);
                A = MXheap[i].top();
                MXheap[i].pop();
            }
        }
        // Rebuild R
        A = InBlock(L[bl[r]], r, A);
        return A;
    }
} dc;

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> q;
    B = sqrt(n);
    for(int i = 1; i <= n; i++)
        cin >> a[i];
    dc.build();
    while(q--)
    {
        int l, r, A;
        cin >> l >> r >> A;
        if(l > r)
        {
            A = dc.update(l, n, A);
            l = 1;
        }
        A = dc.update(l, r, A);
        cout << A << "\n";
    }
    return 0;
}
```
