**剃头** + 扫描线。

显然需要注意到的性质为，每次染色操作的时候，所染的色一定会置顶。

那么染色只会在开始染色后的操作中产生贡献，然后到完全覆盖后消除贡献。

很自然的考虑，预处理颜色的贡献在操作时间序列的存活区间。

当一个颜色的贡献被消除，说明这个颜色被完全覆盖，存在两种情况：

1. 被同一侧的颜色 Knockout，可以用单调栈处理。
2. 被两边的颜色（红色记录前缀染色的单调栈，蓝色记录后缀染色的单调栈）一起 gank，![img](https://cdn.luogu.com.cn/upload/image_hosting/n64w7wp5.webp)。
   显然两边的颜色会一起把下面的颜色覆盖。

考虑到进入顺序，我们还要实现单调栈的底端弹出。

当我们处理好每个颜色存活区间，那么问题就变成，对于每一个 $r$，求 $r$ 所在的所有颜色存活区间中，且左端点在 $l$ 右侧的全部线段数。

显然考虑扫描线，套上一个简单的单点修改+区间查询的线段树维护即可。

时间复杂度：$O((m + q)\log m)$。

::::success[代码]

```cpp
#include<bits/stdc++.h>
using namespace std;
 
int rd() {
	int x = 0, w = 1;
	char ch = 0;
	while (ch < '0' || ch > '9') {
		if (ch == '-') w = -1;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9') {
		x = x * 10 + (ch - '0');
		ch = getchar();
	}
	return x * w;
}
void wt(int x) {
	static int sta[35];
	int f = 1;
	if(x < 0) f = -1,x *= f;
	int top = 0;
	do {
		sta[top++] = x % 10, x /= 10;
	} while (x);
	if(f == -1) putchar('-');
	while (top) putchar(sta[--top] + 48);
}
const int N = 5e5+5;
int n,m,q;
array<int,2> o[N];
vector<array<int,2> > sc[N];
int ans[N];
struct que{
int que[N],hd,tl,st[N];
	int& operator[](const int pos) {return que[pos];}
	void push(int x,int sr) {que[++hd] = x;st[hd] = sr;}
	bool empty(){return hd <= tl;}
	void pop_front(){
		if(empty())return;
		else hd--;
	}
	void pop_back(){
		if(empty())return;
		else tl++;
	}
	int top(){
		if(empty())return 0;
		return que[hd];
	}
	int back(){
		if(empty()) return 0;
		return que[tl + 1];
	}
}q1,q2;

namespace sgt{
#define ls (p << 1)
#define rs (ls | 1)
#define mid ((pl + pr) >> 1)

int t[N<<2];

void push_up(int p) {
	t[p] = t[ls] + t[rs];
}

void update(int p,int pl,int pr,int k,int d) {
	if(pl == pr) {
		t[p] += d;
		return;
	}
	if(k <= mid) update(ls,pl,mid,k,d);
	else update(rs,mid+1,pr,k,d);
	push_up(p);
}

int query(int p,int pl,int pr,int l,int r) {
	if(l <= pl && pr <= r) return t[p];
	int res = 0;
	if(l <= mid) res += query(ls,pl,mid,l,r);
	if(r > mid) res += query(rs,mid+1,pr,l,r);
	return res;
}

}

signed main() {
 	n = rd(),m = rd(),q = rd();
	for(int i = 1;i<=m;i++) {
		int op = rd(),x = rd();
		o[i] = {op,x};
	}
	for(int i = 1;i<=q;i++) {
		int l = rd(),r = rd();
		sc[r].push_back({i,l});
	}
	for(int i = 1;i<=m;i++) {
		auto [op,x] = o[i];
		sc[i].push_back({-1,i});
		if(!op) {
			while(!q1.empty() && q1.top() <= x) {
				int dead = q1.st[q1.hd];
				sc[i].push_back({0,dead});
				q1.pop_front();
			}
			q1.push(x,i);
			while(q2.hd > q2.tl + 1 && min(n - x,q2[q2.tl + 1]) <= min(n - x,q2[q2.tl + 2])) {
				int dead = q2.st[q2.tl + 1];
				sc[i].push_back({0,dead});
				q2.pop_back();
			}
			if(!q2.empty()) q2[q2.tl + 1] = min(n - x,q2[q2.tl + 1]);
			while(!q2.empty() && !min(n - x,q2.back())) {
				int dead = q2.st[q2.tl + 1];
				sc[i].push_back({0,dead});
				q2.pop_back();
			}
		}else {
			x = n - x + 1;
			while(!q2.empty() && q2.top() <= x) {
				int dead = q2.st[q2.hd];
				sc[i].push_back({0,dead});
				q2.pop_front();
			}
			q2.push(x,i);
			while(q1.hd > q1.tl + 1 && min(n - x,q1[q1.tl + 1]) <= min(n - x,q1[q1.tl + 2])) {
				int dead = q1.st[q1.tl + 1];
				sc[i].push_back({0,dead});
				q1.pop_back();
			}
			if(!q1.empty()) q1[q1.tl + 1] = min(n - x,q1[q1.tl + 1]);
			while(!q1.empty() && !min(n - x,q1.back())) {
				int dead = q1.st[q1.tl + 1];
				sc[i].push_back({0,dead});
				q1.pop_back();
			}
		}
	}
	for(int i = 1;i<=m;i++) {
		sort(sc[i].begin(),sc[i].end());
		for(auto [op,x] : sc[i]) {
			if(op == 0) {
				sgt::update(1,1,m,x,-1);
			}else if(op == -1) {
				sgt::update(1,1,m,x,1);
			}else {
				ans[op] = sgt::query(1,1,m,x,i);
			}
		}
	}
	for(int i = 1;i<=q;i++) wt(ans[i]),putchar('\n');
	return 0;
}
```
::::
