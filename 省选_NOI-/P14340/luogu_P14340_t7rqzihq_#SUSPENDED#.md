一道三维偏序裸题。话说 CDQ 为什么是蓝的。

~~为什么掉绿以后发不了题目工单不能建议升紫~~

不会 CDQ 的建议先去 [P3810 【模板】三维偏序（陌上花开）](https://www.luogu.com.cn/problem/P3810) 学习。

### 思路
由题意可得一个学生能满足这两个~~叫兽~~教授的某次要求当且仅当 $x_i \ge A, y_i \ge b, x_i+y_i \ge c$。暴力是 $\mathrm{O}(nq)$ 的，可以拿到 $2$ 分的好成绩。

注意到题目没有强制在线，于是可以用 CDQ。注意到成绩应该大于等于教授的要求而不是小于等于，故不能直接复制模板。

注意到值域是 $10^9$，需要离散化。我偷懒直接把离散化倒了过来然后默写了板子。

### 代码
```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 100005
using namespace std;


struct Node{
	llong a, b, c;
	int id;
} a[N], b[N];
llong tmp[N<<3], n2;
#define idx(x) (n2-(lower_bound(tmp+1, tmp+n2+1, x)-tmp)+1)
int ans[N];
int n, q;

int fwk[N<<3]; // 树状数组
#define lowbit(x) (x&-x)
inline void modify(int x, int k){
	for(int i = x; i <= n2; i += lowbit(i)) fwk[i] += k;
	return;
}
inline int query(int x){
	int res = 0; 
	for(int i = x; i; i ^= lowbit(i)) res += fwk[i]; 
	return res;
}

#define mid ((l+r)>>1)
inline void cdq(int l, int r){ // CDQ 分治
	if(l == r) return;
	cdq(l, mid), cdq(mid+1, r);
	int i = l, j = mid+1, tot = l;
	while(j <= r){
		while(i <= mid && a[i].b <= a[j].b){
			if(!a[i].id) modify(a[i].c, 1);
			b[tot++] = a[i++];
		}
		ans[a[j].id] += query(a[j].c);
		b[tot++] = a[j++];
	}
	for(int k = l; k < i; ++k)
		if(!a[k].id) modify(a[k].c, -1);
	while(i <= mid) b[tot++] = a[i++];
	for(int i = l; i <= r; ++i) a[i] = b[i];
	return;
}

int main(){
	scanf("%d %d", &n, &q); // 输入
	for(int i = 1; i <= n; ++i){
		scanf("%lld %lld", &a[i].a, &a[i].b);
		a[i].c = a[i].a+a[i].b;
		tmp[++n2] = a[i].a, tmp[++n2] = a[i].b, tmp[++n2] = a[i].c;
	}
	for(int i = 1; i <= q; ++i){
		scanf("%lld %lld %lld", &a[i+n].a, &a[i+n].b, &a[i+n].c);
		a[i+n].id = i;
		tmp[++n2] = a[i+n].a, tmp[++n2] = a[i+n].b, tmp[++n2] = a[i].c;
	}
	sort(tmp+1, tmp+n2+1), n2 = unique(tmp+1, tmp+n2+1)-tmp-1;
	for(int i = 1; i <= n+q; ++i) // 离散化
		a[i] = {idx(a[i].a), idx(a[i].b), idx(a[i].c), a[i].id};
	sort(a+1, a+(n+q)+1, [&](Node a, Node b) -> bool{
		return a.a<b.a||a.a==b.a&&(a.b<b.b||a.b==b.b&&(a.c<b.c||a.c==b.c&&a.id<b.id)); 
	}); // 修改操作应在查询前
	cdq(1, n+q);
	for(int i = 1; i <= q; ++i)
		printf("%d\n", ans[i]);
	return 0;
}

```
