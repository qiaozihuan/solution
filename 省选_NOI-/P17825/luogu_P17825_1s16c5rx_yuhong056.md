怎么都是按编号考虑的？

首先这个可以想到一个很朴素的归并：

每次将一堆拆到剩下的两堆，分别排序，在合并回来。

分析一下操作复杂度：

- 拆到剩下两堆：$N$ 次。
- 递归排序：$2f(\frac{N}{2})$。
- 合并：$N$ 次。

这里总操作上界是 $2N\lceil \log_2N\rceil$ 的。

实际上最大点花了 $\sim 9000$ 次操作。

注意合并时会导致数组翻转，因此需要记录排序为升序/降序。
:::info[此版本代码]
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 5e2 + 52;

int n, M;

struct Oper{
	int x, y;
};

vector<Oper>op;
vector<int>stk[4];

void chg(int x, int y) {
	op.push_back({x, y});
	stk[y].push_back(stk[x].back());
	stk[x].pop_back();
}

void stk_sort(int id, int siz, int type) {
	if(siz == 1)return;
	int lid = 0, rid = 0, lsiz = siz >> 1, rsiz = siz - lsiz;
	if(id == 1)lid = 2, rid = 3;
	if(id == 2)lid = 1, rid = 3;
	if(id == 3)lid = 1, rid = 2;
	int lstart = stk[lid].size(), rstart = stk[rid].size();
	for(int i = 1; i <= lsiz; i++)chg(id, lid);
	for(int i = 1; i <= rsiz; i++)chg(id, rid);
	stk_sort(lid, lsiz, !type);
	stk_sort(rid, rsiz, !type);
	for(; lsiz || rsiz;) {
		if(lsiz == 0) {
			chg(rid, id);
			rsiz--;
			continue;
		}
		if(rsiz == 0) {
			chg(lid, id);
			lsiz--;
			continue;
		}
		if((stk[lid].back() < stk[rid].back()) ^ type) {
			chg(lid, id);
			lsiz--;
		} else {
			chg(rid, id);
			rsiz--;
		}
	}
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> M;
	for(int i = 1, id; i <= n; i++) {
		cin >> id;
		stk[1].push_back(id);
	}
	stk_sort(1, n, 0);
	cout << op.size() << '\n';
	for(auto [x, y] : op) {
		cout << x << ' ' << y << '\n';
	}
	return 0;
}
```
:::

好的，接下来就要优化了。

首先：这里合并显然是无法优化的。

尝试把拆分优化一下。

我们可以尝试：只把一堆分出去，而不是两堆都分出去。

我们可以记录一下最终这一堆要堆到哪一个地方。

:::info[将一堆原地排序示例]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/yqpazph3.webp)
:::

:::info[将一堆非原地排序示例]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/1ta37rzn.webp)
:::

可以发现：现在的拆分只需要拆一半，也就是 $\frac{N}{2}$ 次即可。

这样子，操作次数上界是 $1.5N\lceil \log_2N\rceil$。

实际上最大点花了 $\sim 7000$ 次操作，可喜可贺！

:::info[当前版本代码]
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 5e2 + 52;

int n, M;

struct Oper{
	int x, y;
};

vector<Oper>op;
vector<int>stk[4];

void chg(int x, int y) {
	if(x == y)return;
	op.push_back({x, y});
	// cout << x << ' ' << y << endl;
	assert(stk[x].size());
	stk[y].push_back(stk[x].back());
	stk[x].pop_back();
}

void stk_sort(int id, int to_id, int siz, int type) {
	// cout << id << ' ' << to_id << ' ' << siz << ' ' << type << endl;
	if(siz == 1) {
		chg(id, to_id);
		// cout << "END\n";
		return;
	}
	if(id == to_id) {
		int lid = 0, rid = 0, lsiz = siz >> 1, rsiz = siz - lsiz;
		if(id == 1)lid = 2, rid = 3;
		if(id == 2)lid = 1, rid = 3;
		if(id == 3)lid = 1, rid = 2;
		for(int i = 1; i <= lsiz; i++) {
			chg(id, lid);
		}
		stk_sort(lid, lid, lsiz, !type);
		stk_sort(id, rid, rsiz, !type);
		for(; lsiz || rsiz;) {
			if(lsiz == 0) {
				chg(rid, id);
				rsiz--;
				continue;
			}
			if(rsiz == 0) {
				chg(lid, id);
				lsiz--;
				continue;
			}
			if((stk[lid].back() < stk[rid].back()) ^ type) {
				chg(lid, id);
				lsiz--;
			} else {
				chg(rid, id);
				rsiz--;
			}
		}
	} else {
		int lid = 0, rid = 0, lsiz = siz >> 1, rsiz = siz - lsiz;
		if(to_id == 1)lid = 2, rid = 3;
		if(to_id == 2)lid = 1, rid = 3;
		if(to_id == 3)lid = 1, rid = 2;
		for(int i = 1; i <= lsiz; i++) {
			chg(id, lid);
		}
		for(int i = 1; i <= rsiz; i++) {
			chg(id, rid);
		}
		stk_sort(lid, lid, lsiz, !type);
		stk_sort(rid, rid, rsiz, !type);
		for(; lsiz || rsiz;) {
			if(lsiz == 0) {
				chg(rid, to_id);
				rsiz--;
				continue;
			}
			if(rsiz == 0) {
				chg(lid, to_id);
				lsiz--;
				continue;
			}
			if((stk[lid].back() < stk[rid].back()) ^ type) {
				chg(lid, to_id);
				lsiz--;
			} else {
				chg(rid, to_id);
				rsiz--;
			}
		}
	}
	// cout << "END\n";
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> M;
	for(int i = 1, id; i <= n; i++) {
		cin >> id;
		stk[1].push_back(id);
	}
	stk_sort(1, 1, n, 0);
	cout << op.size() << '\n';
	for(auto [x, y] : op) {
		cout << x << ' ' << y << '\n';
	}
	return 0;
}
```
:::

但是其实这个可以继续优化，我们对两种排序分别看一下：
:::info[原地排序]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/x5uvwyi2.webp)

可以发现：这里共花费 $\frac{N}{2}$ 和 $\frac{N}{4}$ 次。但是实际上，我们可以通过只把蓝色部分移过去，花 $\frac{N}{4}$ 次即可！
:::

:::info[非原地排序]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/2jrht5sx.webp)

可以发现：这里共花费 $\frac{N}{2}$ 和 $\frac{N}{4}$ 次。但是实际上，我们可以通过只把蓝色部分移过去，花 $\frac{N}{4}$ 次即可！
:::

所以，这样移动有很多损耗。我们可以特判一下：
```cpp lines=3,4
void chg(int x, int y) {
	if(x == y)return;
	if(op.size() && op.back().x == y && op.back().y == x)op.pop_back();
	else op.push_back({x, y});
	stk[y].push_back(stk[x].back());
	stk[x].pop_back();
}
```
即可。

交一下，发现直接降低到了 $\sim 5300$ 次

:::info[AI 证明严格时间复杂度是 $\mathbb{E}[\text{ops}] = \frac{11}{9} n \log_2 n - c \cdot n + O(1)$]
两类抵消对复杂度的贡献阶数不同：

#### （1）分治下放时的连锁抵消 —— 改变主项常数（从 $\frac{3}{2}$ 降到 $\frac{11}{9}$）
递归树中只会到达 4 种 `(id, to_id)` 组合：$A=(1,1),\ B=(2,2),\ C=(1,3),\ D=(2,3)$。
还要区分当前节点开头的搬运是否已经**被父节点遗留的反向操作吸收完**（一旦子节点的 $\frac{m}{2}$ 次搬运拿去抵消父节点了，`op` 栈里就不会留下它自己的搬运去给孙节点抵消，即**不能连消两代**）：

把“是否被父节点吸收”扩充成 6 个状态做马尔可夫链平稳分布求解：
- $A_0$（未被吸收的 $(1,1)$）：占比 $\frac{1}{9}$，其左儿子 $B$ 会抵消掉 $\frac{1}{2}m$ 次；
- $A_1$（已被吸收的 $(1,1)$）：占比 $\frac{2}{9}$，无法再给儿子抵消；
- $B_0$（未被吸收的 $(2,2)$）：占比 $\frac{5}{18}$，其左儿子 $A$ 会抵消掉 $\frac{1}{2}m$ 次；
- $B_1$（已被吸收的 $(2,2)$）：占比 $\frac{1}{18}$，无法再给儿子抵消；
- $C_0 = (1,3)$：占比 $\frac{3}{18}$，先压 `1 -> 2` 再进 $(1,1)$ 压 `1 -> 2`，同向不抵消；
- $D_0 = (2,3)$：占比 $\frac{3}{18}$，先压 `2 -> 1` 再进 $(1,1)$ 压 `1 -> 2`，抵消 $\frac{1}{2}m$ 次。

每一层中能触发抵消的节点总占比为：
$$\pi_{A_0} + \pi_{B_0} + \pi_{D_0} = \frac{2}{18} + \frac{5}{18} + \frac{3}{18} = \frac{5}{9}$$
每次触发能省下 $2 \times \frac{m}{4} = \frac{1}{2}m$ 步，因此每层的主项系数变为：
$$\frac{3}{2} - \frac{5}{9} \times \frac{1}{2} = \frac{11}{9} \approx 1.2222$$

#### （2）归并首尾碰撞的随机抵消 —— 只贡献 $-\Theta(n)$ 的线性项
在随机排列下：
- 子过程归并收尾时，末尾连续来自同一个栈的元素个数服从几何分布，$\le \sum_{t\ge 1} 2^{-t} = O(1)$；
- 父过程归并开头时，连续取自该栈的元素个数期望也是 $O(1)$。

因此**每个递归节点**在归并交界处期望只能随机抵消 $O(1)$ 步。整棵分治树一共有 $n - 1$ 个内部节点，全部加起来期望节省 **$\Theta(n)$** 步（实测常数综合底层边界后约为 $-0.38\,n$），**不会改变 $n \log_2 n$ 的主项系数**。
:::

接下来我们需要想个办法，优化掉这 $300$ 次操作。

首先安装刚才删掉移动损耗的办法，我们让 $x \to y$ 和 $y \to z$ 合并为一处：
```
void chg(int x, int y) {
	if(x == y)return;
	if(op.size() && op.back().y == x) {
		int px = op.back().x;
		op.pop_back();
		if(px != y)op.push_back({px, y});
	} else {
		op.push_back({x, y});
	}
	stk[y].push_back(stk[x].back());
	stk[x].pop_back();
}
```

可以发现最多只要 $\sim 5100$ 次操作了，可喜可贺！

实际上已经没有什么可以优化的了。

但是，你再看看原来的原地排序和非原地排序，可以发现：一开始的分堆是不必要的，直接用非原地排序扔过去即可。

:::success[代码]
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 5e2 + 52;

int n, M;

struct Oper{
	int x, y;
};

vector<Oper>op;
vector<int>stk[4];

void chg(int x, int y) {
	if(x == y)return;
	if(op.size() && op.back().y == x) {
		int px = op.back().x;
		op.pop_back();
		if(px != y)op.push_back({px, y});
	} else {
		op.push_back({x, y});
	}
	assert(stk[x].size());
	stk[y].push_back(stk[x].back());
	stk[x].pop_back();
}

void stk_sort(int id, int to_id, int siz, int type) {
	if(siz == 1) {
		chg(id, to_id);
		return;
	}
	if(id == to_id) {
		int lid = 0, rid = 0, lsiz = siz >> 1, rsiz = siz - lsiz;
		if(id == 1)lid = 2, rid = 3;
		if(id == 2)lid = 1, rid = 3;
		if(id == 3)lid = 1, rid = 2;
		stk_sort(id, lid, lsiz, !type);
		stk_sort(id, rid, rsiz, !type);
		for(; lsiz || rsiz;) {
			if(lsiz == 0) {
				chg(rid, id);
				rsiz--;
				continue;
			}
			if(rsiz == 0) {
				chg(lid, id);
				lsiz--;
				continue;
			}
			if((stk[lid].back() < stk[rid].back()) ^ type) {
				chg(lid, id);
				lsiz--;
			} else {
				chg(rid, id);
				rsiz--;
			}
		}
	} else {
		int lid = 6 - id - to_id, rid = id;
		int lsiz = siz >> 1, rsiz = siz - lsiz;
		stk_sort(id, lid, lsiz, !type);
		stk_sort(id, rid, rsiz, !type);
		for(; lsiz || rsiz;) {
			if(lsiz == 0) {
				chg(rid, to_id);
				rsiz--;
				continue;
			}
			if(rsiz == 0) {
				chg(lid, to_id);
				lsiz--;
				continue;
			}
			if((stk[lid].back() < stk[rid].back()) ^ type) {
				chg(lid, to_id);
				lsiz--;
			} else {
				chg(rid, to_id);
				rsiz--;
			}
		}
	}
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> M;
	for(int i = 1, id; i <= n; i++) {
		cin >> id;
		stk[1].push_back(id);
	}
	stk_sort(1, 1, n, 0);
	cout << op.size() << '\n';
	for(auto [x, y] : op) {
		cout << x << ' ' << y << '\n';
	}
	return 0;
}
```
:::

:::info[时间复杂度]
现在直接把分堆复杂度没了，只要 $N$ 次合并即可。
:::

---

upd：额等等，怎么只将一开始的分堆删掉就可以了，（那我前面不是白优化了
