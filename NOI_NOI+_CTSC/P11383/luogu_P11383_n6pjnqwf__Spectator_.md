[可能更好的食用体验](/article/n6pjnqwf) $|$ 
[题目传送门](/problem/P11383) $|$ 
[我的其他题解](/user/523641/article?category=2)

------------
### ${\color{#00CD00}\text{思路}}$

方便起见，以下称 Bajtyna 为“甲”，Bitek 为“乙”。

我们考虑是否存在一种划分方案，将所有物品分成两堆，使得甲不论取哪一堆都不会嫉妒，然后我们让乙取走 $b$ 总和更大的那一堆，剩下那一堆给甲就可以了。事实上，可以构造出这样一种划分方案。

1. 先将所有物品按照 $a$ **从大到小排序**。
2. 初始时，左右两堆都为空。
3. 从大到小遍历每一个 $a_i$。每次看左右两堆中**哪一堆的总价值更小**，就把 $a_i$ 加入到那一堆的总价值中，并同时统计这一堆所有 $b_i$ 的和。

可以发现，这样划分后，甲不论取左右哪一堆都不嫉妒。证明很容易：
- 如果甲拿到两堆中价值更大的那一堆，显然不会嫉妒。
- 如果甲拿到价值较小的那一堆，假设是左堆，根据我们的构造方法，右堆最后加入的物品就是整一堆的最小值。而在加入这个最小值之前，左堆的总价值是大于右堆的（否则这个物品就会被加入左堆）。也即，右堆的总价值减去右堆的最小值小于左堆，因此甲不会嫉妒。

划分出两堆之后，把 $b$ 之和更大的那一堆给乙即可。时间复杂度 $O(n\log n)$，代码极其简单。

------------
### ${\color{#00CD00}\text{代码}}$

:::success[Code - C++]{open}
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 5;
long long n, A1, A2, B1, B2;
int a[N], b[N], id[N], ans[N];
signed main(){
	cin.tie(nullptr) -> sync_with_stdio(false);
	cin >> n; iota(id + 1, id + 1 + n, 1);
	for(int i=1; i<=n; i++) cin >> a[i];
	for(int i=1; i<=n; i++) cin >> b[i];
	sort(id+1, id+1+n, [](int i, int j){return a[i] > a[j];});
	for(int i=1, j=id[1]; i <= n; j = id[++i]){
		if(A1 < A2) A1 += a[j], B1 += b[j], ans[j] = 0;
		else A2 += a[j], B2 += b[j], ans[j] = 1;
	}
	bool flag = B2 <= B1;
	for(int i=1; i<=n; i++) cout << (ans[i] ^ flag) << ' ';
	return 0;
}
```
:::
