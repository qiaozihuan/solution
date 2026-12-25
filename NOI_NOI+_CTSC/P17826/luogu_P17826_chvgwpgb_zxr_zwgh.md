**思路**

~~写的代码实在是太丑了，纪念一下~~。

思路参考：[这篇题解](https://www.luogu.com.cn/article/swkh3jds)。

首先不会被水淹没的柱子一定是前缀最大值或后缀最大值，这个的判重可以考虑求出区间最大值的位置，然后统计前面的前缀最大值和后面的后缀最大值数量，经典兔队线段树问题，不会的先去看 [P4198 楼房重建](https://www.luogu.com.cn/problem/P4198)。

不带修使用兔队线段树，可以解决 4 操作，5 操作是一个接雨水的经典问题，对于单个点可以找到左侧最大值和右侧最大值取 $\min$，然后减去高度，这里由于要对区间每个点都做这个过程，所以我们考虑可以维护一个前缀最大值之和和后缀最大值之和，减去区间内高度和即可，这一部分实际上很简单，可以自己画图理解一下，不理解可以先看下面。

带修的情况对于操作 1 显然是简单的，操作 2 和 3 考虑利用懒标记进行，考虑我们需要记录的有什么：

$maxx$：区间最大值。

$sum$：区间元素和。

$precnt$：区间内部成为前缀最大值的位置数量。

$presum$：区间内每个位置对应的前缀最大值之和。

这里的第四个东西就是为了维护操作 5，形象地，若原区间是 $[1,5,3,6,4]$，则其前缀最大值序列为 $[1,5,5,6,6]$，$presum$ 为 $1+5+5+6+6=23$，这就是最后填充完雨水后区间内雨水高度，减去原高度就是答案了。

前两个的区间修改显然很简单，对于 $precnt$，区间加对其不会进行影响，区间赋值会使其变成区间长度，对于 $presum$，区间加会使其加上区间长度乘上加的数，区间赋值则是直接把其赋值成 $sum$。

**code**
```
#include<bits/stdc++.h>
using namespace std;
int n , q;
int a[200005];
struct node{
	int left , right;
	pair<long long , int> maxx;
	int precnt;
	long long sum , presum;
	long long lazyadd , lazyasg;
}tree1[800005] , tree2[800005];//前缀线段树和后缀线段树
long long outmax = 0;
void modify1(int root , long long k) {
	tree1[root].maxx = make_pair(k , tree1[root].right);
	tree1[root].sum = (tree1[root].right - tree1[root].left + 1) * k;
	tree1[root].precnt = tree1[root].right - tree1[root].left + 1;
	tree1[root].presum = tree1[root].sum;
	tree1[root].lazyadd = 0;
	tree1[root].lazyasg = k;
}
void add1(int root , long long k) {
	tree1[root].maxx.first += k;
	tree1[root].sum += (tree1[root].right - tree1[root].left + 1) * k;
	tree1[root].presum += (tree1[root].right - tree1[root].left + 1) * k;
	if(tree1[root].lazyasg != -1) tree1[root].lazyasg += k;
	else tree1[root].lazyadd += k;
}
void spread1(int root) {
	if(tree1[root].lazyasg != -1) {
		modify1(2 * root , tree1[root].lazyasg);
		modify1(2 * root + 1 , tree1[root].lazyasg);
		tree1[root].lazyasg = -1;
	}
	if(tree1[root].lazyadd != 0) {
		add1(2 * root , tree1[root].lazyadd);
		add1(2 * root + 1 , tree1[root].lazyadd);
		tree1[root].lazyadd = 0;
	}
}
int calccnt1(int root , long long x) {
	if(tree1[root].left == tree1[root].right) {
		return tree1[root].maxx.first >= x;
	}
	spread1(root);
	if(tree1[2 * root].maxx.first >= x) {
		return calccnt1(2 * root , x) + tree1[root].precnt - tree1[2 * root].precnt;
	}
	return calccnt1(2 * root + 1 , x);
}
long long calcsum1(int root , long long x) {
	if(tree1[root].left == tree1[root].right) {
		return max(x , tree1[root].maxx.first); 
	}
	spread1(root);
	if(tree1[2 * root].maxx.first >= x) {
		return calcsum1(2 * root , x) + tree1[root].presum - tree1[2 * root].presum;
	}
	return x * (tree1[2 * root].right - tree1[2 * root].left + 1) + calcsum1(2 * root + 1 , x);
}
void build1(int root , int l , int r) {
	tree1[root].lazyadd = 0 , tree1[root].lazyasg = -1;
	tree1[root].left = l , tree1[root].right = r;
	if(l == r) {
		tree1[root].maxx = make_pair(a[l] , l);
		tree1[root].sum = a[l];
		tree1[root].precnt = 1;
		tree1[root].presum = a[l];
		return;
	}
	int mid = (l + r) / 2;
	build1(2 * root , l , mid);
	build1(2 * root + 1 , mid + 1 , r);
	tree1[root].maxx = max(tree1[2 * root].maxx , tree1[2 * root + 1].maxx);
	tree1[root].sum = tree1[2 * root].sum + tree1[2 * root + 1].sum;
	tree1[root].precnt = tree1[2 * root].precnt + calccnt1(2 * root + 1 , tree1[2 * root].maxx.first);
	tree1[root].presum = tree1[2 * root].presum + calcsum1(2 * root + 1 , tree1[2 * root].maxx.first);
}
void update1(int root , int x , long long k) {
	if(tree1[root].left == tree1[root].right) {
		modify1(root , k);
		return;
	}
	spread1(root);
	int mid = (tree1[root].left + tree1[root].right) / 2;
	if(x <= mid) update1(2 * root , x , k);
	if(x > mid) update1(2 * root + 1 , x , k);
	tree1[root].maxx = max(tree1[2 * root].maxx , tree1[2 * root + 1].maxx);
	tree1[root].sum = tree1[2 * root].sum + tree1[2 * root + 1].sum;
	tree1[root].precnt = tree1[2 * root].precnt + calccnt1(2 * root + 1 , tree1[2 * root].maxx.first);
	tree1[root].presum = tree1[2 * root].presum + calcsum1(2 * root + 1 , tree1[2 * root].maxx.first);
}
void update_asg1(int root , int l , int r , long long k) {
	if(tree1[root].left >= l && tree1[root].right <= r) {
		modify1(root , k);
		return;
	}
	spread1(root);
	int mid = (tree1[root].left + tree1[root].right) / 2;
	if(l <= mid) update_asg1(2 * root , l , r , k);
	if(r > mid) update_asg1(2 * root + 1 , l , r , k);
	tree1[root].maxx = max(tree1[2 * root].maxx , tree1[2 * root + 1].maxx);
	tree1[root].sum = tree1[2 * root].sum + tree1[2 * root + 1].sum;
	tree1[root].precnt = tree1[2 * root].precnt + calccnt1(2 * root + 1 , tree1[2 * root].maxx.first);
	tree1[root].presum = tree1[2 * root].presum + calcsum1(2 * root + 1 , tree1[2 * root].maxx.first);
}
void update_add1(int root , int l , int r , long long k) {
	if(tree1[root].left >= l && tree1[root].right <= r) {
		add1(root , k);
		return;
	}
	spread1(root);
	int mid = (tree1[root].left + tree1[root].right) / 2;
	if(l <= mid) update_add1(2 * root , l , r , k);
	if(r > mid) update_add1(2 * root + 1 , l , r , k);
	tree1[root].maxx = max(tree1[2 * root].maxx , tree1[2 * root + 1].maxx);
	tree1[root].sum = tree1[2 * root].sum + tree1[2 * root + 1].sum;
	tree1[root].precnt = tree1[2 * root].precnt + calccnt1(2 * root + 1 , tree1[2 * root].maxx.first);
	tree1[root].presum = tree1[2 * root].presum + calcsum1(2 * root + 1 , tree1[2 * root].maxx.first);
}
pair<long long , int> query_max(int root , int l , int r) {
	if(tree1[root].left >= l && tree1[root].right <= r) {
		return tree1[root].maxx;
	}
	spread1(root);
	int mid = (tree1[root].left + tree1[root].right) / 2;
	pair<long long , int> ans = make_pair(-1 , -1); 
	if(l <= mid) ans = max(ans , query_max(2 * root , l , r));
	if(r > mid) ans = max(ans , query_max(2 * root + 1 , l , r));
	return ans;
}
long long query_sum(int root , int l , int r) {
	if(tree1[root].left >= l && tree1[root].right <= r) {
		return tree1[root].sum;
	}
	spread1(root);
	int mid = (tree1[root].left + tree1[root].right) / 2;
	long long ans = 0;
	if(l <= mid) ans += query_sum(2 * root , l , r);
	if(r > mid) ans += query_sum(2 * root + 1 , l , r);
	return ans;
}
int query_cnt1(int root , int l , int r) {
	if(tree1[root].left >= l && tree1[root].right <= r) {
		long long tmp = calccnt1(root , outmax);
		outmax = max(outmax , tree1[root].maxx.first);
		return tmp;
	}
	spread1(root);
	int mid = (tree1[root].left + tree1[root].right) / 2 , ans = 0;
	if(l <= mid) ans += query_cnt1(2 * root , l , r);
	if(r > mid) ans += query_cnt1(2 * root + 1 , l , r);
	return ans;
}
long long query_pre1(int root , int l , int r) {
	if(tree1[root].left >= l && tree1[root].right <= r) {
		long long tmp = calcsum1(root , outmax);
		outmax = max(outmax , tree1[root].maxx.first);
		return tmp;
	}
	spread1(root);
	int mid = (tree1[root].left + tree1[root].right) / 2;
	long long ans = 0;
	if(l <= mid) ans += query_pre1(2 * root , l , r);
	if(r > mid) ans += query_pre1(2 * root + 1 , l , r);
	return ans;
}
void modify2(int root , long long k) {
	tree2[root].maxx = make_pair(k , tree2[root].right);
	tree2[root].sum = (tree2[root].right - tree2[root].left + 1) * k;
	tree2[root].precnt = tree2[root].right - tree2[root].left + 1;
	tree2[root].presum = tree2[root].sum;
	tree2[root].lazyadd = 0;
	tree2[root].lazyasg = k;
}
void add2(int root , long long k) {
	tree2[root].maxx.first += k;
	tree2[root].sum += (tree2[root].right - tree2[root].left + 1) * k;
	tree2[root].presum += (tree2[root].right - tree2[root].left + 1) * k;
	if(tree2[root].lazyasg != -1) tree2[root].lazyasg += k;
	else tree2[root].lazyadd += k;
}
void spread2(int root) {
	if(tree2[root].lazyasg != -1) {
		modify2(2 * root , tree2[root].lazyasg);
		modify2(2 * root + 1 , tree2[root].lazyasg);
		tree2[root].lazyasg = -1;
	}
	if(tree2[root].lazyadd != 0) {
		add2(2 * root , tree2[root].lazyadd);
		add2(2 * root + 1 , tree2[root].lazyadd);
		tree2[root].lazyadd = 0;
	}
}
int calccnt2(int root , long long x) {
	if(tree2[root].left == tree2[root].right) {
		return tree2[root].maxx.first >= x;
	}
	spread2(root);
	if(tree2[2 * root + 1].maxx.first >= x) {
		return calccnt2(2 * root + 1 , x) + tree2[root].precnt - tree2[2 * root + 1].precnt;
	}
	return calccnt2(2 * root , x);
}
long long calcsum2(int root , long long x) {
	if(tree2[root].left == tree2[root].right) {
		return max(x , tree2[root].maxx.first); 
	}
	spread2(root);
	if(tree2[2 * root + 1].maxx.first >= x) {
		return calcsum2(2 * root + 1 , x) + tree2[root].presum - tree2[2 * root + 1].presum;
	}
	return x * (tree2[2 * root + 1].right - tree2[2 * root + 1].left + 1) + calcsum2(2 * root , x);
}
void build2(int root , int l , int r) {
	tree2[root].lazyadd = 0 , tree2[root].lazyasg = -1;
	tree2[root].left = l , tree2[root].right = r;
	if(l == r) {
		tree2[root].maxx = make_pair(a[l] , l);
		tree2[root].sum = a[l];
		tree2[root].precnt = 1;
		tree2[root].presum = a[l];
		return;
	}
	int mid = (l + r) / 2;
	build2(2 * root , l , mid);
	build2(2 * root + 1 , mid + 1 , r);
	tree2[root].maxx = max(tree2[2 * root].maxx , tree2[2 * root + 1].maxx);
	tree2[root].sum = tree2[2 * root].sum + tree2[2 * root + 1].sum;
	tree2[root].precnt = tree2[2 * root + 1].precnt + calccnt2(2 * root , tree2[2 * root + 1].maxx.first);
	tree2[root].presum = tree2[2 * root + 1].presum + calcsum2(2 * root , tree2[2 * root + 1].maxx.first);
}
void update2(int root , int x , long long k) {
	if(tree2[root].left == tree2[root].right) {
		modify2(root , k);
		return;
	}
	spread2(root);
	int mid = (tree2[root].left + tree2[root].right) / 2;
	if(x <= mid) update2(2 * root , x , k);
	if(x > mid) update2(2 * root + 1 , x , k);
	tree2[root].maxx = max(tree2[2 * root].maxx , tree2[2 * root + 1].maxx);
	tree2[root].sum = tree2[2 * root].sum + tree2[2 * root + 1].sum;
	tree2[root].precnt = tree2[2 * root + 1].precnt + calccnt2(2 * root , tree2[2 * root + 1].maxx.first);
	tree2[root].presum = tree2[2 * root + 1].presum + calcsum2(2 * root , tree2[2 * root + 1].maxx.first);
}
void update_asg2(int root , int l , int r , long long k) {
	if(tree2[root].left >= l && tree2[root].right <= r) {
		modify2(root , k);
		return;
	}
	spread2(root);
	int mid = (tree2[root].left + tree2[root].right) / 2;
	if(l <= mid) update_asg2(2 * root , l , r , k);
	if(r > mid) update_asg2(2 * root + 1 , l , r , k);
	tree2[root].maxx = max(tree2[2 * root].maxx , tree2[2 * root + 1].maxx);
	tree2[root].sum = tree2[2 * root].sum + tree2[2 * root + 1].sum;
	tree2[root].precnt = tree2[2 * root + 1].precnt + calccnt2(2 * root , tree2[2 * root + 1].maxx.first);
	tree2[root].presum = tree2[2 * root + 1].presum + calcsum2(2 * root , tree2[2 * root + 1].maxx.first);
}
void update_add2(int root , int l , int r , long long k) {
	if(tree2[root].left >= l && tree2[root].right <= r) {
		add2(root , k);
		return;
	}
	spread2(root);
	int mid = (tree2[root].left + tree2[root].right) / 2;
	if(l <= mid) update_add2(2 * root , l , r , k);
	if(r > mid) update_add2(2 * root + 1 , l , r , k);
	tree2[root].maxx = max(tree2[2 * root].maxx , tree2[2 * root + 1].maxx);
	tree2[root].sum = tree2[2 * root].sum + tree2[2 * root + 1].sum;
	tree2[root].precnt = tree2[2 * root + 1].precnt + calccnt2(2 * root , tree2[2 * root + 1].maxx.first);
	tree2[root].presum = tree2[2 * root + 1].presum + calcsum2(2 * root , tree2[2 * root + 1].maxx.first);
}
int query_cnt2(int root , int l , int r) {
	if(tree2[root].left >= l && tree2[root].right <= r) {
		long long tmp = calccnt2(root , outmax);
		outmax = max(outmax , tree2[root].maxx.first);
		return tmp;
	}
	spread2(root);
	int mid = (tree2[root].left + tree2[root].right) / 2 , ans = 0;
	if(r > mid) ans += query_cnt2(2 * root + 1 , l , r);
	if(l <= mid) ans += query_cnt2(2 * root , l , r);
	return ans;
}
long long query_pre2(int root , int l , int r) {
	if(tree2[root].left >= l && tree2[root].right <= r) {
		long long tmp = calcsum2(root , outmax);
		outmax = max(outmax , tree2[root].maxx.first);
		return tmp;
	}
	spread2(root);
	int mid = (tree2[root].left + tree2[root].right) / 2;
	long long ans = 0;
	if(r > mid) ans += query_pre2(2 * root + 1 , l , r);
	if(l <= mid) ans += query_pre2(2 * root , l , r);
	return ans;
}
int query1(int l , int r) {
	outmax = 0;
	return query_cnt1(1 , l , r);
}
long long query2(int l , int r) {
	outmax = 0;
	return query_pre1(1 , l , r);
}
long long query3(int l , int r) {
	outmax = 0;
	return query_cnt2(1 , l , r);
}
long long query4(int l , int r) {
	outmax = 0;
	return query_pre2(1 , l , r); 
}
int main() {
	cin >> n >> q;
	for(int i = 1 ; i <= n ; i++) cin >> a[i];
	build1(1 , 1 , n);
	build2(1 , 1 , n);
	while(q--) {
		int op;
		cin >> op;
		if(op == 1) {
			int i;
			long long x;
			cin >> i >> x;
			update1(1 , i , x);
			update2(1 , i , x);
		}else if(op == 2) {
			int l , r;
			long long x;
			cin >> l >> r >> x;
			update_asg1(1 , l , r , x);
			update_asg2(1 , l , r , x);
		}else if(op == 3) {
			int l , r;
			long long x;
			cin >> l >> r >> x;
			update_add1(1 , l , r , x);
			update_add2(1 , l , r , x);
		}else if(op == 4) {
			int l , r;
			cin >> l >> r;
			int pos = query_max(1 , l , r).second;
			cout << query1(l , pos) + query3(pos , r) - 1 << "\n";
		}else if(op == 5) {
			int l , r;
			cin >> l >> r;
			int pos = query_max(1 , l , r).second;
			cout << query2(l , pos) - query_sum(1 , l , pos) + query4(pos , r) - query_sum(1 , pos , r) << "\n"; 
		}
	}
	return 0;
}
```
