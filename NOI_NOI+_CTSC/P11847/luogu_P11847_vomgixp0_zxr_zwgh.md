为了做这道题专门学了主席树和决策单调性，所以写篇题解记录一下。

思路源于这位大佬的题解 [here](https://www.luogu.com.cn/article/deunoa1q)。

**题意**

有 $n$ 道题目，第 $i$ 道答对得 $a_i$ 分，答错扣 $b_i$ 分，有 $Q$ 个 $k$，对于每个 $k$ 求出至少选 $k$ 道题做的情况下，有 $k$ 道题的正确性被反转后，至少可以保证得多少分。

**思路**

首先反转一道题对最终答案的影响是 $a_i+b_i$，因此使分数最小的方案一定是反转 $a_i+b_i$ 最大的 $k$ 道题，所以就很容易想到去按 $a_i+b_i$ 排序，这里以从大到小排序为例，这样的话被反转的题目一定就是所选题目集合中的一段前缀，因此我们可以考虑枚举这个前缀和后面的分界点，在分界点前的题目的贡献就是 $-b_i$，分界点后题目的贡献就是 $a_i$。

那么很显然的一个想法就是在分界点前选 $k$ 个 $b_i$ 最小的，然后在分界点后全选。

前面这个东西可以用主席树来维护，后面的直接前缀和就可以，这样的话枚举一个分界点，时间复杂度 $O(qn \log n)$。

考虑怎么优化，我们发现主席树和这个前缀和基本是不可能优化的了，即便可以也最多 $O(qn)$，所以只能考虑对枚举进行优化：

这里可以感性理解一下，详细证明可以参考上面那篇题解，这里提供一种想法：我们理解成在前面集合中精挑细选才选出来了 $k$ 个，并且已经是最优了的，那么当 $k$ 增大时，还要在前面的池子里选更多的数，如果把分界点往回缩，只能去选那些很劣的题目，本来缩了的那部分题目在前面的池子里可以作为精选，而在后面就只能作为保底，相当于浪费了一部分本来价值很高的元素，所以分界点一定随 $k$ 增大而增大。

因此这个东西就是一个决策单调性问题，分治即可。

**code**

```
#include<bits/stdc++.h>
using namespace std;
int n , Q , cnt;
int root[200005];
struct tree{
	int left , right , num;
	long long value;
}tree[6000005];
struct node{
	int a , b;
}t[200005];
struct query{
	int num , id;
}q[200005] , p[200005];
bool cmp1(node x , node y) { return x.a + x.b > y.a + y.b;}
bool cmp2(query x , query y) { return x.num < y.num;}
long long ans[200005] , sum[200005];
int update(int pre , int l , int r , int x) {
	int cur = ++cnt;
	tree[cur] = tree[pre];
	tree[cur].num++;
	tree[cur].value += p[x].num;
	if(l == r) return cur;
	int mid = (l + r) / 2;
	if(x <= mid) tree[cur].left = update(tree[pre].left , l , mid , x);
	else tree[cur].right = update(tree[pre].right , mid + 1 , r , x);
	return cur;
}
long long query(int root , int l , int r , int k) {
	if(k == 0) return 0;
	if(l == r) return tree[root].value;
	int mid = (l + r) / 2;
	if(tree[tree[root].left].num >= k) return query(tree[root].left , l , mid , k);
	else return tree[tree[root].left].value + query(tree[root].right , mid + 1 , r , k - tree[tree[root].left].num);
}
void solve(int l , int r , int optl , int optr) {
	if(l > r) return;
	int mid = (l + r) / 2 , L , nl;
	L = nl = max(optl , q[mid].num);
	for(int i = L ; i <= optr ; i++) {
		long long tmp = sum[n] - sum[i] - query(root[i] , 1 , n , q[mid].num);
		if(tmp > ans[q[mid].id]) {
			ans[q[mid].id] = tmp;
			nl = i;
		}
	}
	solve(l , mid - 1 , optl , nl);
	solve(mid + 1 , r , nl , optr);
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0) , cout.tie(0);
	memset(ans , -0x3f , sizeof ans);
	cin >> n >> Q;
	for(int i = 1 ; i <= n ; i++) cin >> t[i].a >> t[i].b;
	for(int i = 1 ; i <= Q ; i++) cin >> q[i].num , q[i].id = i;
	sort(t + 1 , t + n + 1 , cmp1);
	for(int i = 1 ; i <= n ; i++) {
		p[i].num = t[i].b;
		p[i].id = i;
		sum[i] = sum[i - 1] + t[i].a;
	}
	sort(q + 1 , q + Q + 1 , cmp2);
	sort(p + 1 , p + n + 1 , cmp2);
	for(int i = 1 ; i <= n ; i++) t[p[i].id].b = i;
	for(int i = 1 ; i <= n ; i++) root[i] = update(root[i - 1] , 1 , n , t[i].b);
	solve(1 , Q , 0 , n);
	for(int i = 1 ; i <= Q ; i++) cout << ans[i] << "\n";
	return 0;
}
```
