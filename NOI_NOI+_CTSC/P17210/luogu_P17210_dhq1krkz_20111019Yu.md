### 题意

你需要将区间 $[1,n]$ 划分成若干段，每一段有代价函数 $w(l,r)=b[r]+\sum\limits_{i=l}^r\sum\limits_{j=i+1}^r[a_i=a_j]$，求最小划分代价。

### 题解

首先代价函数 $w(l,r)$ 有：
$$w(l,r)+w(l+1,r-1)\geq w(l,r-1)+w(l+1,r)$$

这个很好证明，因此 $f$ 数组具有决策单调性。

然后推荐看 [在线决策单调性地皮还能单老哥分治做？](https://www.luogu.com.cn/article/vqf42hah)，看完就会了。

我们可以使用简易 LARSCH 算法在 $\mathcal{O}(n\log n)$ 通过。

算法的具体思路如下：

- 令 $solve(l,r)$ 表示处理到 $[l,r]$ 区间，$\leq l$ 的已经处理完，$r$ 处理完了从 $\leq l$ 转移的情况。
- 然后对于 $mid$ 转移完 $[p_l,p_r]$ 的答案，进入 $solve(l,mid)$。
- 计算 $(l,mid]$ 对 $r$ 的贡献，进入 $solve(mid,r)$。

注意 $f_i(i\leq l)$ 的值都求完了，然后进入 $solve(l,mid)$ 之前，$f_{mid}$ 已经算完了从 $\leq l$ 转移情况，可以递归下去，然后 $f_r$ 完成了 $\leq mid$ 的转移情况，进入 $solve(mid,r)$。

每一次递归要用的值都知道了，所以是正确的。

注意到每一层都把 $[1,n]$ 遍历了一遍所以 $T(n)=2T(\frac{n}{2})+\mathcal{O}(n)=\mathcal{O}(n\log n)$。

记得开两个莫对维护 $w$，不然查询范围会来回跳，不保证复杂度。

### code
::::success[$\mathcal{O}(n\log n)$]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n, a[500005], b[500005], c[500005], p[500005], f[500005];
struct Mo{
    int L = 1, R;
    int cnt[500005], res;
    void add(int x){
        res += cnt[x]++;
    }
    void del(int x){
        res -= --cnt[x];
    }
    int query(int l, int r){
        while(L > l) add(a[--L]);
        while(R < r) add(a[++R]);
        while(L < l) del(a[L++]);
        while(R > r) del(a[R--]);
        return res + b[r];
    }
} A, B;

void solve(int l, int r){
    if(r - l == 1) return;
    int mid = l + r >> 1;
    for( int i = p[l]; i <= p[r]; i++ ){
        int val = f[i] + A.query(i + 1, mid);
        if(f[mid] >= val){
            f[mid] = val;
            p[mid] = i;
        }
    }
    solve(l, mid);
    for( int i = l + 1; i <= mid; i++ ){
        int val = f[i] + B.query(i + 1, r);
        if(f[r] >= val){
            f[r] = val;
            p[r] = i;
        }
    }
    solve(mid, r);
    return;
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for( int i = 1; i <= n; i++ ) cin >> a[i];
    for( int i = 1; i <= n; i++ ) c[i] = a[i];
    for( int i = 1; i <= n; i++ ) cin >> b[i];
    sort(c + 1, c + n + 1);
    int m = unique(c + 1, c + n + 1) - c - 1;
    for( int i = 1; i <= n; i++ ) a[i] = lower_bound(c + 1, c + m + 1, a[i]) - c;
    memset(f, 0x3f, sizeof(f));
    int val = A.query(0, n);
    f[n] = val, f[0] = 0;
    solve(0, n);
    for( int i = 1; i <= n; i++ ) cout << f[i] << ' ';
    return 0;
}
```

::::

### extra

刚学的时候很疑惑二分队列，整体二分，简易 LARSCH，SMAWK 的区别在哪里，思考了一下午作出了如下总结：

- 二分队列拉完了，难写边界多。
- SMAWK 和 Wilber 难写常数大，搞工程用这个。
- 整体二分适用于转移式长成 $f_{i,j}=f_{i-1,k}+w(k+1,j)$。
- 简易 LARSCH 适用于转移式长成 $f_i=f_j+w(j+1,i)$。
- 整体二分能做的一般简易 LARSCH 都能做，只是常数问题。
- 简易二分能做的可能整体二分需要加一个 cdq 分治，根据需要自行选择。

### 后话
Register_int 就是强啊。
