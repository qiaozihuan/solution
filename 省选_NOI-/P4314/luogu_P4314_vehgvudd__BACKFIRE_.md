# P4314 CPU 监控

### 前言

[P4314 CPU 监控](https://www.luogu.com.cn/problem/P4314)

[blog](https://www.luogu.com.cn/blog/JJL0610666/p4314-cpu-jian-kong)

没有了历史最大值就是模版题。

## 思路分析

首先思考在进行操作之后的 $ans$ 数组。

1. $\text{原数组}$
2. $\text{原数组} + \sum{\text{加操作}} $
3. $\text{赋值数组}$
4. $\text{赋值数组} + \sum{\text{赋值后加操作}}$

---

如何去维护呢?

考虑只有加操作怎么做，首先 `push_down`，将 $x$ 的 $tag$ 传递给 $son_x$，$ans \leftarrow last_{ans} + tag$ ，$maxn = \max{\{ans\}}$ 但是我们不可能去维护所有点的历史 **lazy tag** 所以需要取最值，那么结果就是

$max\_ans = \max\{last_{ans} + sum_i\} = last_{ans} + \max{\{sum_i\}}$

同理在维护赋值的时候也可以用 **lazy tag** ，如果赋值了则之前加操作全部清零。

---

~~别的不说了，管你听没听懂，看就完了~~ 。

# AC Code

```cpp
#include <bits/stdc++.h>
#define ls(u) (u << 1)
#define rs(u) ((u << 1) | 1)
using namespace std;

inline int read(){
	int x = 0, f = 1;
	char ch = getchar();
	while(!isdigit(ch)){
		if(ch == '-')f = -1;
		ch = getchar();
	}
	while(isdigit(ch)){
		x = (x << 1) + (x << 3) + (ch ^ 48);
		ch = getchar();
	}
	return x * f;
}
inline void print(int x){
	if(x < 0)x = -x, putchar('-');
	if(x > 9)print(x / 10);
	putchar(x % 10 + '0');
}

const int T = 1e5 + 5;
class ddd{
	public:
		int a[T], ans[T << 2], max_ans[T << 2], sum[T << 2], val[T << 2], max_sum[T << 2], max_val[T << 2];
		bool vis[T << 2];
		
		inline void build(int s, int t, int p){
			if(s == t){
				ans[p] = max_ans[p] = a[s];
				return ;
			}
			int mid = (s + t) >> 1;
			build(s, mid, ls(p));
			build(mid + 1, t, rs(p));
			push_up(p);
		}
		
		inline int query(int l, int r, int s, int t, int p){
			if(l <= s && t <= r)return ans[p];
			push_down(p);
			int mid = (s + t) >> 1, cnt = -0x7fffffff;
			if(l <= mid)cnt = query(l, r, s, mid, ls(p));
			if(mid < r)cnt = max(cnt, query(l, r, mid + 1, t, rs(p)));
			return cnt;
		}
		
		inline int query_max(int l, int r, int s, int t, int p){
			if(l <= s && t <= r)return max_ans[p];
			push_down(p);
			int mid = (s + t) >> 1, cnt = -0x7fffffff;
			if(l <= mid)cnt = query_max(l, r, s, mid, ls(p));
			if(mid < r)cnt = max(cnt, query_max(l, r, mid + 1, t, rs(p)));
			return cnt;
		}
		
		inline void add(int l, int r, int c, int s, int t, int p){
			if(l <= s && t <= r){
				updatesum(c, c, p);
				return ;
			}
			push_down(p);
			int mid = (s + t) >> 1;
			if(l <= mid)add(l, r, c, s, mid, ls(p));
			if(mid < r)add(l, r, c, mid + 1, t, rs(p));
			push_up(p); 
		}
		
		inline void change(int l, int r, int c, int s, int t, int p){
			if(l <= s && t <= r){
				updateval(c, c, p);
				return ;
			}
			push_down(p);
			int mid = (s + t) >> 1;
			if(l <= mid)change(l, r, c, s, mid, ls(p));
			if(mid < r)change(l, r, c, mid + 1, t, rs(p));
			push_up(p);
		}
	private:
		inline void push_up(int p){
			ans[p] = max(ans[ls(p)], ans[rs(p)]);
			max_ans[p] = max(max_ans[ls(p)], max_ans[rs(p)]);//push_down 用子节点更新叶节点 
		}
		
		inline void updatesum(int sums, int max_sums, int p){
			if(vis[p]){
				max_val[p] = max(max_val[p], val[p] + max_sums);
				val[p] += sums; 
			}else{
				max_sum[p] = max(max_sum[p], sum[p] + max_sums);
				sum[p] += sums;
			}
			max_ans[p] = max(max_ans[p], ans[p] + max_sums);
			ans[p] += sums;
		}
		
		inline void updateval(int vals, int max_vals, int p){
			if(vis[p]){
				max_val[p] = max(max_val[p], max_vals);
			}else{
				vis[p] = 1;
				max_val[p] = max_vals;
			}
			max_ans[p] = max(max_ans[p], max_vals); 
			ans[p] = val[p] = vals;
		}
		
		inline void push_down(int p){
			updatesum(sum[p], max_sum[p], ls(p)); 
			updatesum(sum[p], max_sum[p], rs(p));
			sum[p] = max_sum[p] = 0;
			if(vis[p]){
				updateval(val[p], max_val[p], ls(p));
				updateval(val[p], max_val[p], rs(p));
				vis[p] = 0;
				val[p] = max_val[p] = 0;
			}
		}
}u;
signed main(){
	int t = read();
	for(int i = 1;i <= t;i++)
		u.a[i] = read();
	u.build(1, t, 1); 
	int e = read();
	while(e--){
		char op;
		cin >> op;
		int x = read(), y = read();
		if(op == 'Q')
			print(u.query(x, y, 1, t, 1)), putchar('\n');
		else
			if(op == 'A')
				print(u.query_max(x, y, 1, t, 1)), putchar('\n');
			else
				if(op == 'P')
					u.add(x, y, read(), 1, t, 1);
				else
					u.change(x, y, read(), 1, t, 1);
	}
	return 0;
}
