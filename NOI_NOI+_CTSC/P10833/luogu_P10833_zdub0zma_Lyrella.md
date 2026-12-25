# 简要题意

给定一个长度为 $n$ 的序列 $A$，求所有满足下面条件的区间个数。

对于一个区间 $[l,r]$，若满足 $A_l,A_{l+1}\dots A_r$ 恰好能对应从 $1$ 到 $r-l+1$ 的一个排列，则该区间满足条件。

# 思路

对于这种计数的问题，我们可以分治，但分治中心的选择需要斟酌一下。我们知道如果我确定了一个区间的长度，那么它的最大值也就确定了，所以我们可以选择区间最大值作为分治中心。但最大值所在的位置往往不是区间中点，所以可以比较左右两部分的大小，统计包含分治中心的区间时就枚举长度较短的一边。那么对于一个区间我又应该如何 $O(1)$ 判断是否合法呢？

有一个套路就是记录一个 $las_i$ 表示 $A_i$ 上一次出现的位置，若 $\forall i\in[l,r],las_i<l$，那么区间合法。这个就是求静态区间最大值，可以用 $\text{st}$ 表存一下。

然后你也许会发现这个做法的复杂度和启发式合并非常类似所以它是 $O(n\log n)$ 的。

# 代码

```cpp
int n, a[N], id[N];
int st[2][N][25], lg[N] = {- 1};

void init(){
    for(int j = 1; (1 << j) < n; ++j)for(int i = 1; i + (1 << j) - 1 <= n; ++i){
        st[0][i][j] = a[st[0][i][j - 1]] < a[st[0][i + (1 << j - 1)][j - 1]] ? st[0][i + (1 << j - 1)][j - 1] : st[0][i][j - 1];
        st[1][i][j] = max(st[1][i][j - 1], st[1][i + (1 << j - 1)][j - 1]);
    }
}
int fd(int l, int r, int op){
    int j = lg[r - l + 1];
    if(! op)return a[st[0][l][j]] < a[st[0][r - (1 << j) + 1][j]] ? st[0][r - (1 << j) + 1][j] : st[0][l][j];
    return max(st[op][l][j], st[op][r - (1 << j) + 1][j]);
}

int ans;
void sol(int l, int r){
    if(l > r)return;
    if(l == r)return(void)(ans += a[st[0][l][0]] == 1);
    int pos = fd(l, r, 0), bg = max(l, pos - a[pos] + 1), ed = min(r, pos + a[pos] - 1);
    if(pos - bg <= ed - pos)for(int i = bg; i + a[pos] - 1 <= ed; ++i)ans += fd(i, i + a[pos] - 1, 1) < i;
    else for(int i = ed; i - a[pos] + 1 >= bg; --i)ans += fd(i - a[pos] + 1, i, 1) <= i - a[pos];
    sol(l, pos - 1), sol(pos + 1, r);
}

signed main(){
    // fileio(fil);
    n = rd(); for(int i = 1, x; i <= n; ++i)st[0][i][0] = i, a[i] = x = rd(), st[1][i][0] = id[x], id[x] = i;
    for(int i = 1; i <= n; ++i)lg[i] = lg[i >> 1] + 1;
    init(); sol(1, n);
    cout << ans;
    return 0;
}
```
