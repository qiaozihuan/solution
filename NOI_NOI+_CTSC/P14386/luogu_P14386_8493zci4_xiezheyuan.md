## 简要题意

这是一道通信题。

你需要实现两个函数：

- `void Anna(int N,long long X,int K,int P[])` 表示有一个长度为 $N$ 的 $01$ 序列 $a$ 和一个整数 $X$，你需要用序列 $a$ 记录 $X$，但是其中 $K$ 个位置 $P_0,P_1,\cdots,P_{K-1}$ 是损坏的，这些位置恒为 $0$。你可以调用 `void Set(int pos, int val)` 来设定 $a_{\mathrm{pos}}$ 为 $\mathrm{val}$。
- `long long Bruno(int N,int A[])` 给定一个长度为 $N$ 的序列 $A$，表示 `Anna` 函数中记录的序列 $a$，你需要返回记录对象 $X$ 的值。注意损坏的位置不会给出。

$N=150,1\leq X\leq 10^{18},1\leq K\leq 40$。一次测试会将你的 `Anna` 函数和 `Bruno` 函数调用 $Q=10^3$ 次，因此请注意时间复杂度。

## 思路

第一次做通信题。

常规的做法有很多，其中一种的大致思路是将相邻的两位看成一组，如果一组中某位被损坏了，就让这两个位置都设定为 $0$，否则有 $11,10,01$ 三种情况，可以看成一个三进制数表示。另外全都设定为 $0$ 很浪费，如果只有一位损坏，可以考虑利用剩下的一位试图编码 $10,01$。

这样的做法在精心设计的数据下可能会炸，考虑随机化。我们随机生成一个排列来替代原本的 $a$ 的下标即可。由于随机数种子固定，生成的随机数也是固定的，所以可以在两个函数中均使用相同的种子。

这样子可以通过 $N=150$，但是如果我们要求 $N=120$ 呢？

考虑异或线性基的性质，我们给每个位置随机生成一个权值 $w_i$。然后将没有破坏的位置插入到线性基中。这样 $X$ 有极大概率在这一组基的张成空间内（后文会计大致估计这个概率），那么可以找到一组线性组合。

具体实现的话将极大线性无关组的值是如何由权值构造的记录下来（用一个 `vector`）即可。注意这个 `vector` 可能会有多次重复，只保留奇数次重复。

注意到这组线性组合一定可以写成若干个没有破坏的位置的权值的异或和，于是可以将这些位置全部修改为 $1$，其余的位置全部修改为 $0$。

至于 `Bruno` 函数，我们可以使用相同的随机数种子，生成相同的权值，将 $a$ 为 $1$ 的位置的权值异或起来即可。


现在我们来对这个做法的正确率进行估计。

记 $X$ 的二进制表示最多有 $d$ 位，则一组秩为 $z$ 的基，可以将 $X$ 线性表出的概率是：

$$
P(z,d)=\frac{2^d-2^z}{2^d}
$$

证明是平凡的，因为秩为 $z$ 的基，根据基的线性无关性，可以表示 $2^z$ 个数，而至多 $d$ 位二进制数，有 $2^d$ 个。

考虑随机生成权值，相当于每次维护一个数 $z$ 表示当前基的大小，初始时 $z=0$，每次有 $P(z,d)=\frac{2^d-2^z}{2^d}$ 的概率（本题 $d=60$）可以令 $z\leftarrow z+1$，求 $n-k$ 次操作后 $z$ 的期望。

这个期望求解比较困难，改为求到达 $z=d$ 的期望次数，即：

$$
\sum_{i=0}^{d-1}\frac{2^d}{2^d-2^i}=\sum_{i=0}^{d-1}\frac{1}{1-2^{i-d}}\approx \sum_{i=0}^{d-1}1+2^{i-d}=d+2^{-d}\sum_{i=0}^{d-1}2^{i}=O(d)
$$

而我们可以进行 $n-k$ 次操作，这是绰绰有余的。

## 代码

[UOJ Submission](https://uoj.ac/submission/728588)。

```cpp
#include <bits/stdc++.h>
#include "Broken_device_lib.h"
using namespace std;

using i64 = long long;
void Set(int pos, int bit);

i64 basis[65];
vector<int> ids[65];

void deal(vector<int>& vct){
    map<int,int> mp;
    for(int i : vct) mp[i]++;
    vct.clear();
    for(auto [i, v] : mp){
        if(v & 1) vct.emplace_back(i);
    }
}

void insert(i64 x, int id){
    vector<int> vct; vct.emplace_back(id);
    for(int i=62;~i;i--){
        if(!(x & (1ll << i))) continue;
        if(!basis[i]){
            basis[i] = x, ids[i] = vct;
            deal(ids[i]);
            return;
        }
        x ^= basis[i];
        for(int j : ids[i]) vct.emplace_back(j);
    }
}

auto query(i64 x){
    vector<int> vct;
    for(int i=62;~i;i--){
        if(!(x & (1ll << i))) continue;
        x ^= basis[i];
        for(int j : ids[i]) vct.emplace_back(j);
    }
    deal(vct);
    map<int,bool> mp;
    for(int i : vct)  mp[i] = true;
    return mp;
}

void Anna(int n, i64 x, int k, int p[]){
    mt19937 rnd(20090328); // 据说用自己的生日作为随机数种子，会有好运！
    uniform_int_distribution<i64> dist(2, i64(1e18));
    map<int,bool> broken;
    for(int i=0;i<k;i++) broken[p[i] + 1] = true;
    for(int i=1;i<=n;i++){
        i64 v = dist(rnd);
        if(!broken[i]) insert(v, i);
    }
    auto res = query(x);
    for(int i=1;i<=n;i++){
        if(res[i]) Set(i - 1, 1);
        else Set(i - 1, 0);
    }
    for(int i=60;~i;i--) basis[i] = 0, ids[i].clear();
}

i64 Bruno(int n, int a[]){
    mt19937 rnd(20090328);
    uniform_int_distribution<i64> dist(2, i64(1e18));
    i64 ans = 0;
    for(int i=0;i<n;i++){
        i64 v = dist(rnd);
        if(a[i]) ans ^= v;
    }
    return ans;
}

// Written by xiezheyuan
```
