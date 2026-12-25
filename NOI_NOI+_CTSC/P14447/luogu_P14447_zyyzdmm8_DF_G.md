## 题解
设全局最大攻击力为 $M$，拥有它的生物记为 $C$。

$C$ 先手吃掉所有 $b_j \le M$ 的生物。剩下的都满足 $b_j > M$，它们互相之间谁都打不动（所有攻击力都 $\le M$），**必然存活**。唯一的悬念是 $C$ 自己：如果高防组里有人攻击力 $\ge b_C$，它就被反杀；否则它也活下来。

若存在多个最大攻击力，选 $b_C$ 最小的那个 $C$，因为它最容易被反杀，留下的最少。

这个蒟蒻没有办法直接维护 $C$ 因为修改会改变全局最大攻击力，也就改变了 $C$ 是谁。在线段树上直接维护 $C$ 很别扭。

那么我们**把每组生物内部先消化掉，压成一个代表**。

设一组生物内部最大攻击力为 $M$。吃完 $b \le M$ 的之后，剩下 $b > M$ 的都无法被淘汰，$C$ 自己可能被反杀。所以这一组的结局只取决于三件事：

- `sum`：组内生物数量
- `mx`：组内出现过的最大攻击力
- `mn`：组内代表的防御力（那个攻击力最大的生物，如果它幸存）

按防御力坐标建线段树即可。我们在合并 $L,R$ 时，合并后的最大攻击力是 $\max(L_{.mx}, R_{.mx})$。那么我们考虑：
- $L_{.mx} \ge R_{.mx}$。$L$ 不比 $R$ 弱，$R$ 的代表（防御 $R_{mn} \le R_{.mx} \le L_{.mx}$）会被 $L$ 干掉。
- $R_{.mx} > L_{.mx}$。$R$ 的攻击力更强，但 $L$ 可以抢先手。
  - 若 $L_{.mx} \ge R_{.mn}$：$L$ 能吃掉 $R$ 的代表，代表取 $L$（防御更小更有利别人杀）
  - 否则：$L$ 吃不动，代表取 $R$。

::::info[思考]
注意情形 2 里 $mn$ 也可能取 $L_{.mn}$，$R$ 更强不代表 $R$ 的代表一定活，它可能在 $L$ 手上先死。取 $L_{.mn}$ 是因为 $L$ 的代表防御更小，更有利于让后续的高防区间把它反杀掉，减少剩余数。
::::

这个蒟蒻写的代码很⑩，所以建议自己写。
::::success[P14447]
```c++
#include<bits/stdc++.h>
using namespace std;

typedef pair<int,int> pii;
const int N = 4e5 + 5;
const int M = 2e6 + 5;
const int INF = 2e9;

int n,q,cnt,tot;
int a[N],b[N],d[M];
int qv[N],qx[N],qy[N];
multiset<int> S[M];

struct node {
	int sum,mx,mn;
} tr[M << 2];

inline node merge(node L,node R) {
	node now;
	now.sum = L.sum + R.sum;
	if(L.mx >= R.mx) now.mx = L.mx,now.mn = L.mn;
	else now.mx = R.mx,now.mn = (L.mx >= R.mn ? L.mn : R.mn);
	return now;
}

inline void pushup(int u) {
	tr[u] = merge(tr[u << 1],tr[u << 1 | 1]);
}

inline void upd(int u,int x) {
	tr[u].mx = -INF;
	tr[u].mn = INF;
	tr[u].sum = S[x].size();
	if(S[x].size()) {
		tr[u].mx = *S[x].rbegin();
		tr[u].mn = x;
	}
}

void build(int u,int l,int r) {
	if(l == r) {
		upd(u,l);
		return;
	}
	int mid = (l + r) >> 1;
	build(u << 1,l,mid);
	build(u << 1 | 1,mid + 1,r);
	pushup(u);
}

void modify(int u,int l,int r,int x) {
	if(l == r) {
		upd(u,l);
		return;
	}
	int mid = (l + r) >> 1;
	if(x <= mid) modify(u << 1,l,mid,x);
	else modify(u << 1 | 1,mid + 1,r,x);
	pushup(u);
}

node query(int u,int l,int r,int ql,int qr) {
	if(ql <= l && r <= qr) return tr[u];
	int mid = (l + r) >> 1;
	if(qr <= mid) return query(u << 1,l,mid,ql,qr);
	if(ql > mid) return query(u << 1 | 1,mid + 1,r,ql,qr);
	return merge(query(u << 1,l,mid,ql,qr),query(u << 1 | 1,mid + 1,r,ql,qr));
}

inline int work() {
	int x = tr[1].mx;
	int y = tr[1].mn;
	if(x == tot) return 1;
	node tmp = query(1,1,tot,x + 1,tot);
	if(x < y) return tmp.sum;
	if(y <= tmp.mx) return tmp.sum;
	return tmp.sum + 1;
}

int main() {
	scanf("%d%d",&n,&q);
	for(int i = 1;i <= n;i ++) {
		scanf("%d%d",&a[i],&b[i]);
		d[++cnt] = a[i],d[++cnt] = b[i];
	}
	for(int i = 1;i <= q;i ++) {
		scanf("%d%d%d",&qv[i],&qx[i],&qy[i]);
		d[++cnt] = qx[i],d[++cnt] = qy[i];
	}
	sort(d + 1,d + 1 + cnt);
	tot = unique(d + 1,d + 1 + cnt) - d - 1;
	for(int i = 1;i <= n;i ++) {
		a[i] = lower_bound(d + 1,d + 1 + tot,a[i]) - d;
		b[i] = lower_bound(d + 1,d + 1 + tot,b[i]) - d;
	}
	for(int i = 1;i <= q;i ++) {
		qx[i] = lower_bound(d + 1,d + 1 + tot,qx[i]) - d;
		qy[i] = lower_bound(d + 1,d + 1 + tot,qy[i]) - d;
	}
	for(int i = 1;i <= n;i ++) S[b[i]].insert(a[i]);
	build(1,1,tot);
	printf("%d\n",work());
	for(int i = 1;i <= q;i ++) {
		int id = qv[i];
		S[b[id]].erase(S[b[id]].find(a[id]));
		modify(1,1,tot,b[id]);
		a[id] = qx[i],b[id] = qy[i];
		S[b[id]].insert(a[id]);
		modify(1,1,tot,b[id]);
		printf("%d\n",work());
	}
	return 0;
}
```
