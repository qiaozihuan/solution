前言：CDQ 分治好题。

## 暴力 $O(n^2)$

考虑暴力怎么做。

不难发现可以维护一个每个数字出现次数的前缀和。

令 $sum_{x,i}$ 表示前 $i$ 个位置里 $x$ 的出现次数。

要取区间 $[l,r]$ 内 $x$ 的出现次数，只需求 $sum_{x,r} - sum_{x,l-1}$ 即可（其它数字同理）。

枚举左右端点 $l,r$，由于数字种类只有 4 个，暴力枚举比较大小即可。

时间复杂度为 $O(n^2)$。

## 弱化版#1——只有 $A \in \{0,1\}$

我们考虑只有 $A \in \{ 0,1 \}$ 怎么写。

此时 $A$ 是一个 01 序列，令当前数字为 $x$，另一个数字为 $y$，我们只需考虑 $y$ 的出现次数**小于** $x$ 即可。

可列出下列式子：
$$
sum_{x,r}-sum_{x,l-1} > sum_{y,r}-sum_{y,l-1}
$$
移项得：
$$
sum_{x,r}-sum_{y,r} > sum_{x,l-1}-sum_{y,l-1}
$$
这个式子十分重要，请务必记住。

那么显然我们只需维护 $val_i = sum_{x,i}-sum_{y,i}$ 即可。

具体地，遍历右端点 $r$，可以维护当前右端点 $r$ 左边的所有左端点 $l$，查询前缀 $r-1$ 符合上述式子的最小 $l$ 即可。

## 弱化版#2——只有 $A \in \{ 0,1,2 \}$

进一步地，我们考虑只有 $A \in \{ 0,1,2 \}$ 怎么写。

同样令当前数字为 $x$，另外两个数字为 $y_0, y_1$。

式子同弱化版#1，不再赘述。

令 $val_{0,i} = sum_{x,i}-sum_{y_0, i}$，$val_{1,i} = sum_{x,i}-sum_{y_1, i}$。

那么我们需要保证：
$$
\begin{cases}
val_{0,r} > val_{0,l-1} \\
val_{1,r} > val_{1,l-1}
\end{cases}
$$
显然这是一个**二维偏序**，可以使用树状数组或归并排序写，这里不详细展开具体做法。

## 正解

最后来考虑原题目 $A \in \{ 0,1,2,3 \}$ 怎么写。

令当前数字为 $x$，另外三个数字为 $y_0, y_1, y_2$。

类似弱化版#2，我们可以列出如下式子：
$$
\begin{cases}
val_{0,r} > val_{0,l-1} \\
val_{1,r} > val_{1,l-1} \\
val_{2,r} > val_{2,l-1}
\end{cases}
$$
显然是一个**三维偏序**。这里讲解 CDQ 解法。

不会三维偏序的可以先去模板题学习：[P3810 【模板】三维偏序 / 陌上花开 - 洛谷](https://www.luogu.com.cn/problem/P3810)

### 从模板题到本题

模板题 P3810 要求对每个元素 $i$，统计满足 $a_j \le a_i,\ b_j \le b_i,\ c_j \le c_i$ 的 $j$ 的数量（$j \ne i$）。  
本题的区别在于：

1. 本题要求的是**严格小于**，模板题是**小于等于**。
2. 本题要最大化的是 $r - (l-1)$，而不是统计数量。
3. 本题中同一个下标 $i$ 既可能是左端点 $l-1$，也可能是右端点 $r$，需要拆成两类点。

---

树状数组擅长维护前缀 $\le$ 的信息，不擅长严格 $<$。  
对每个不等式 $val_{d,r} > val_{d,l-1}$，等价于：
$$
val_{d,l-1} \le val_{d,r} - 1
$$

所以我们把**右端点**的三个坐标都减 1，左端点保持原值。  
这样条件就从严格小于变成了小于等于。

---

注意到同一个下标 $i$ 既可能是某个子数组的左端点 $k = l-1$，也可能是另一个子数组的右端点 $r$。  
所以把每个下标拆成两个点：

- `type = 0`：左端点，$id = i$，三个坐标是 $val_{d,i}$，范围 $i \in [0, n]$。
- `type = 1`：右端点，$id = i$，三个坐标是 $val_{d,i} - 1$，范围 $i \in [1, n]$。

总共 $2n+1$ 个点，存在数组 `a[0..2n]` 中。

```cpp
for(int i = 0; i <= n; ++i){   // 左端点
    a[i].id = i;
    a[i].type = 0;
    a[i].a = sum[x][i] - sum[y0][i];
    a[i].b = sum[x][i] - sum[y1][i];
    a[i].c = sum[x][i] - sum[y2][i];
}
for(int i = 1; i <= n; ++i){   // 右端点
    int idx = i + n;
    a[idx].id = i;
    a[idx].type = 1;
    a[idx].a = sum[x][i] - sum[y0][i] - 1;
    a[idx].b = sum[x][i] - sum[y1][i] - 1;
    a[idx].c = sum[x][i] - sum[y2][i] - 1;
}
```

回忆一下三维偏序的标准做法：

1. 按第一维 $a$ 排序。
2. CDQ 分治，递归处理左右两半。
3. 合并时，把左右两半分别按第二维 $b$ 排序，用双指针保证 $b$ 有序。
4. 用树状数组维护第三维 $c$ 的前缀信息。

本题中，树状数组维护的是**前缀最小的左端点 $id$**，因为我们要最小化 $l-1$，从而最大化区间长度。

注意：树状数组是取 min 的，不能直接清空，必须记录旧值并倒序恢复。

```cpp
void cdq(int l, int r){
    if(l == r) return;
    int mid = (l + r) >> 1;
    cdq(l, mid);
    cdq(mid+1, r);
	
    sort(a+l, a+mid+1, cmp_b);
    sort(a+mid+1, a+r+1, cmp_b);
    
    int i = l, j = mid+1;		//双指针
    for(; j <= r; ++j){
        while(i <= mid && a[i].b <= a[j].b){
            if(a[i].type == 0) upd(a[i].c + C, a[i].id);		//左端点更新
            ++i;
        }
        if(a[j].type == 1){							//右端点查询
            int min_id = ask(a[j].c + C);
            if(min_id != INF) ans = max(ans, a[j].id - min_id);		//区间长度 = r-l+1 = r - (l-1)
        }
    }
    
    // 回滚树状数组
    //his 在 upd 函数中维护
    for(int k = his.size()-1; k >= 0; --k){		//记得要倒序，读者可以思考下为什么要倒序回溯
        tr[his[k].first] = his[k].second;
    }
    his.clear();
}
```

### 复杂度分析

- 外层 $x$ 有 4 种。
- 每种 $x$ 构造 $2n+1$ 个点。
- CDQ 分治每层排序 $O(n \log n)$，共 $O(\log n)$ 层，总 $O(n \log^2 n)$。
- 总体 $4 \times O(n \log^2 n)$，$n = 10^5$ 可以过。

::::success[Code]

```cpp
#include <bits/stdc++.h>
#define ll long long
#define pll pair<ll,ll>
#define ld long double
#define ull unsigned ll
#define il inline
using namespace std;

const ll INF = 1e18;
ll n,A[100100], sum[4][100100], ans;

// 令当前数字为 x，另外三个数字为 y
// sum[x][r]-sum[x][l-1] > sum[y][r]-sum[y][l-1]
// sum[x][r]-sum[y][r] > sum[x][l-1]-sum[y][l-1]
// 可以转换为三维偏序
// 用 cdq + 树状数组写。
// 注意是拟序关系，即小于号
// 树状数组更好维护偏序关系（<=号），将式子转换为
// sum[x][r]-sum[y][r] - 1 >= sum[x][l-1]-sum[y][l-1]

struct T{
    ll a,b,c, cnt = 0, id;
    bool type;
    //type 用来分左右端点，l=0, r=1
}a[200100];
bool cmp_a(T x, T y){
    if(x.a != y.a) return x.a < y.a;
    if(x.b != y.b) return x.b < y.b;
    if(x.c != y.c) return x.c < y.c;
    return x.type < y.type;
}
bool cmp_b(T x, T y){
    return x.b < y.b;
}

// 树状数组维护前缀min
ll tr[200100], tot;
ll C;       //c的偏移量
vector<pll> his;
void upd(ll x, ll val){
    for(;x<=tot+10;x+=(x&-x)){
        if(tr[x] > val){
            his.push_back({x, tr[x]});
            tr[x] = val;
        }
        
    }
}
ll ask(ll x){
    ll res = INF;
    for(;x>0;x-=(x&-x)){
        res = min(res, tr[x]);
    }
    return res;
}

void cdq(ll l,ll r){
    if(l == r) return;

    ll mid = (l+r) >> 1;
    cdq(l,mid);
    cdq(mid+1,r);

    sort(a+l, a+mid+1, cmp_b);
    sort(a+mid+1, a+r+1, cmp_b);

    ll i=l, j=mid+1;
    for(;j<=r;++j){
        while(i<=mid && a[i].b <= a[j].b){
            if(a[i].type == 0) upd(a[i].c+C, a[i].id);
            ++i;
        }
        if(a[j].type == 1){
            ll min_id = ask(a[j].c+C);
            if(min_id != INF) ans = max(ans, a[j].id-min_id);
        }
    }

    for(int i=his.size()-1;i>=0;--i){
        //倒序回溯树状数组
        tr[his[i].first] = his[i].second;
    }
    his.clear();
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    
    cin>>n;
    for(int i=1;i<=n;++i){
        cin>>A[i];
        ll x = A[i];
        for(ll y=0;y<=3;++y){
            if(x == y) sum[y][i] = sum[y][i-1] + 1;
            else sum[y][i] = sum[y][i-1];
        }
    }
    
    for(int x=0;x<=3;++x){
        for(int tmp=0,y=0;y<=3;++y){
            if(x == y) continue;
            ++tmp;
            for(int i=0;i<=n;++i){      //左端点
                ll val = sum[x][i] - sum[y][i];
                if(tmp == 1){
                    a[i].a = val;
                }else if(tmp == 2){
                    a[i].b = val;
                }else{
                    a[i].c = val;
                }
                a[i].id = i;
                a[i].type = 0;
            }
            for(int i=1;i<=n;++i){      //右端点
                ll idx = i+n;
                ll val = sum[x][i] - sum[y][i];
                if(tmp == 1){
                    a[idx].a = val-1;
                }else if(tmp == 2){
                    a[idx].b = val-1;
                }else{
                    a[idx].c = val-1;
                }
                a[idx].id = i;
                a[idx].type = 1;
            }
        }

        tot = 2*n;
        C = n+1;
        sort(a, a+tot+1, cmp_a);
        memset(tr, 0x3f, sizeof(tr));
        ans = 0;

        cdq(0, tot);

        cout<<ans<<' ';
    }
    
    return 0;
}
```

::::

完结撒花✌️！！！
