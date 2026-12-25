[01-Trie 板子。](https://oi-wiki.org/string/trie/#%E7%BB%B4%E6%8A%A4%E5%BC%82%E6%88%96%E5%92%8C)

01-Trie 的插入和修改等过于基础，这里不多赘述，那么主要的问题就成了如何维护全局加 1。

考察一个数加 1 时其二进制的变化情况——其最低位的 0 变为 1，且此 0 之前的 1 全部翻转为 0（如 $(1100111)_2 + 1 = (1101000)_2$），也即从低至高位地找到一段连续的 1。

因此，我们将字典树改为从低至高位地存储，每次全局加 1 时则递归向下不断交换 01 子树直至遇到第一个 0 即可。

不过如何支持修改呢？

可以记录当前总共进行的加 1 操作次数 $t$，以及对于每个数 $a_i$ 在此前未加上的 1 次数 $v_i$（也即上一次 0 操作时的 $t$ 值）。

那么就得到了平凡的代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10, H = 19;
int n, q, root, a[N], v[N], t, idx, op, x, y;
int ch[N * H][2], cnt[N * H], xorv[N * H];
//分别存储子节点、每个节点存储数的数量及子树异或和
void pushup(int u){//上传信息
	cnt[u] = xorv[u] = 0;
	if (ch[u][1])cnt[u] = (cnt[ch[u][1]] &= 1),
	xorv[u] = (xorv[ch[u][1]] << 1) | cnt[ch[u][1]];
	if (ch[u][0])cnt[u] ^= (cnt[ch[u][0]] &= 1),
	xorv[u] ^= xorv[ch[u][0]] << 1;
}
void insert(int &u, int v, int d){
	if (!u)u = ++ idx;//新建节点
	if (d == H)return void(cnt[u] ^= 1);
	insert(ch[u][v & 1], v >> 1, d + 1), pushup(u);
}
void erase(int &u, int v, int d){
	if (d == H)return void(cnt[u] ^= 1);
	erase(ch[u][v & 1], v >> 1, d + 1), pushup(u);
}
void add_in_all(int u){//全局加 1
	swap(ch[u][0], ch[u][1]);//交换左右节点
	if (ch[u][0])add_in_all(ch[u][0]);
	pushup(u);
}
int main(){
	ios::sync_with_stdio(0), cin.tie(0), cin >> n >> q;
	for (int i = 1; i <= n; i ++)
		cin >> a[i], insert(root, a[i], 1);
	while (q -- && cin >> op)
		if (!op)cin >> x >> y, erase(root, a[x] + t - v[x], 1),
		insert(root, y, 1), a[x] = y, v[x] = t;
		else if (op == 1)++ t, add_in_all(root);
		else cout << xorv[root] << '\n';
	return 0;
}
```
