省流：主要介绍的解法是排序处理第一维 $a_i$，分治处理第二维 $b_i$，树状数组处理第三维 $c_i$。

---

# 三维偏序的定义

## 数学定义
给定 $n$ 个三维点构成的集合 $S = \\{P_1, P_2, \dots, P_n\\}$，其中每个点 $P_i = (a_i, b_i, c_i)$。

对于任意两点 $P_i, P_j \in S$，定义偏序关系 $\preceq$ 为：
$$
P_j \preceq P_i \iff 
\begin{cases}
a_j \leq a_i \\
b_j \leq b_i \\
c_j \leq c_i \\
j \neq i
\end{cases}
$$

## 问题描述
对于每个点 $P_i$，计算满足 $P_j \preceq P_i$ 的点 $P_j$ 的数量：
$$
\operatorname{f}(i) = \left| \\{ P_j \in S \mid P_j \preceq P_i \\} \right|
$$

## 算法复杂度比较
| 方法                | 时间复杂度         | 空间复杂度 |
|---------------------|-------------------|------------|
| 暴力枚举            | $O(n^2)$          | $O(n)$     |
| CDQ分治+树状数组    | $O(n\log^2 n)$    | $O(n)$     |
| 分块                | $O(n\sqrt{n})$    | $O(n)$     |

## 示例计算
给定点集：
$$
\begin{aligned}
P_1 &= (1, 3, 2) \\
P_2 &= (1, 2, 1) \\
P_3 &= (2, 2, 3)
\end{aligned}
$$

则：
$$
\begin{aligned}
f(1) &= 1 \quad (P_2 \preceq P_1) \\
f(2) &= 0 \\
f(3) &= 2 \quad (P_1, P_2 \preceq P_3)
\end{aligned}
$$

---

# solution
## 文字解释
不难想到排序处理第一维 $a_i$，分治处理第二维 $b_i$，树状数组处理第三维 $c_i$。

首先，可以注意到按照 $a_i$ 排序后，有且仅有 $j<i$ 时，$p_j$ 可能对 $\operatorname{f}(i)$ 造成贡献。

然后分治体现在归并排序中，在处理区间 $[pl, pr]$ 时，假设 $[pl, mid]$，$(mid, pr]$ 中已经在更小的分治中变得有序（显然 $pl = pr$ 时已经有序，这也是分治边界条件），那么可以考虑双指针，对于 $\forall i \in (mid, pr]$ 找出所有 $j$ 满足 $j \in [pl, mid]\cap a_j < a_i$。

此时就可以将 $c_j$ 加入权值树状数组，然后查询即可。

## code
此处省去了头文件与 IO 部分。
```cpp
const int N = 1e5 + 10;
int n, k, p[N];
struct node{
	int a, b, c, id, cnt;
	bool operator<(const node &rhs) const {
        if (a != rhs.a) return a < rhs.a;
        if (b != rhs.b) return b < rhs.b;
        return c < rhs.c;
    }
    bool operator==(const node &rhs) const {
        return a == rhs.a && b == rhs.b && c == rhs.c;
    }
}a[N], tmp[N];
int tr[N << 1], ans[N], cnt[N];
void add(int x, int v){for(int i = x; i <= k; i += (i & -i)) tr[i] += v;}
int query(int x){int res = 0;for(int i = x; i; i -= (i & -i)) res += tr[i]; return res;}

void sol(int pl, int pr){
	if(pl == pr) return; 
	int mid = pl + pr >> 1;
	sol(pl, mid), sol(mid + 1, pr);
	int i = pl, j = mid + 1, k = pl;
    while (i <= mid && j <= pr) {
        if (a[i].b <= a[j].b) {
            add(a[i].c, a[i].cnt);
            tmp[k++] = a[i++];
        } else {
            ans[a[j].id] += query(a[j].c);
            tmp[k++] = a[j++];
        }
    }
    while (i <= mid) {
        add(a[i].c, a[i].cnt);
        tmp[k++] = a[i++];
    }while (j <= pr) {
        ans[a[j].id] += query(a[j].c);
        tmp[k++] = a[j++];
    }
    for (i = pl; i <= mid; i++) add(a[i].c, -a[i].cnt); // 清空树状数组
    for (i = pl; i <= pr; i++) a[i] = tmp[i];
} 

signed main(){
	// 1. 按照 a 排序。 
	// 2. 分治处理 b。 
	// 3. 树状数组处理 c。 
	n = read(), k = read();
	for(int i = 1; i <= n; i++) a[i].a = read(), a[i].b = read(), a[i].c = read(), a[i].cnt = 1;
	int m = 1;
	sort( a + 1, a + 1 + n );
	for (int i = 2; i <= n; i++) {
        if(a[i] == a[m]) a[m].cnt++;
        else a[++m] = a[i];
    }
    for(int i = 1; i <= m; i++) a[i].id = i;
	sol(1, m);
	for(int i = 1; i <= m; i++) ans[a[i].id] += a[i].cnt - 1;
	for(int i = 1; i <= m; i++) cnt[ans[a[i].id]] += a[i].cnt;
	for(int i = 0; i < n; i++) write(cnt[i]);
	flush();
	return 0;
}
```
## 复杂度分析
### 时间复杂度
排序 $O(n \log n)$，分治 $O(n \log n)$，树状数组操作 $O(\log k)$。
- **最优情况**：O(n log n log k)
- **最坏情况**：O(n log n log k)
  
### 空间复杂度
$O(n + k)$ 存储点和树状数组。
