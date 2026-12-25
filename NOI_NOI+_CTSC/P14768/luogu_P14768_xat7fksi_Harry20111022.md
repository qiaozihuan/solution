[题目传送门](https://www.luogu.com.cn/problem/P14768)

首先考虑如何求出最少需要的横档数量。不难发现，一个横档相当于交换了相邻的两条垂直线上当前经过的数，因此整个梯子结构对应的最终结果是一个排列，而最少横档数就等于该排列的逆序对数。

于是问题被划分为两个部分：
1. 确定每次插入或删除横档时，实际交换的是哪两个元素；
2. 动态维护整个排列的逆序对数量。

先考虑第一部分，确定每次插入或删除横档时，实际交换的是哪两个元素。

由于插入横档和删除横档在效果上是一样的，所以接下来插入和删除一起考虑。

每个数从起点向下移动，经过的路径是一条链。我们将每个横档的左右端点视为**关键点**，并记录每个数依次经过了哪些关键点。由于每个横档产生两个关键点，所以关键点总点数是 $O(m+q)$ 的。

交换某个时刻的两个数就相当于交换这两个数的后续路径，需要分裂和合并，可以用平衡树维护。开 $n$ 个平衡树，为了方便查找父亲，先建好第 $i$ 课平衡树的根 $root[i]$，同时保证 $root[i]$ 的优先级最小，使得 $root[i]$ 不会被换下去（我用的是小根堆）。但是问题依然存在，怎么确定要交换哪两个数呢？

我们开 $n$ 个 set，每个 set $s[i]$ 维护第 $i$ 条垂直线上的关键点高度 $h$ 和这个关键点在平衡树中对应的 $id$。假设要在高度 $h$ 处添加一个连接第 $a$ 条和第 $a+1$ 条垂直线的横档。那么在 $s[a]$ 上二分比 $h$ 小的第一个关键点，同时获取它的 $id$。从 $id$ 开始一直往 $id$ 的父亲 $fa[id]$ 跳，直到跳到根节点，即链的顶端，这时根据根节点的值就能知道第 $a$ 条垂直线在高度 $h$ 时的数了。同理就能求得第 $a+1$ 条垂直线的数，然后交换这两个数的后续路径即可。

由于树高是 $O(\log (m+q))$ 的，所以找父亲的时间复杂度也是 $O(\log (m+q))$ 的。

接下来是第二部分，计算全局逆序对数量。

设 $p$ 为当前的排列，表示从第 $p[i]$ 条垂直线向下走到垂直线的终点时的位置是 $i$。

定义

$$f(i,j) = \begin{cases}
  1 & p[\min(i,j)] > p[\max(i,j)] \\
  0 & p[\min(i,j)] < p[\max(i,j)]
\end{cases}$$

即表示 $i$ 和 $j$ 是否为逆序对。

不妨设 $i < j$，枚举一下就能发现，当两个数 $p[i]$ 和 $p[j]$ 被交换时，除了 $f(i,j)$ 的改变，只有 $i < k < j$ 且 $\min(p[i],p[j]) < p[k] < \max(p[i],p[j])$ 时，$f(i,k) + f(k,j)$ 才会发生改变。

于是这部分就变成了查询矩形内点的数量，并支持单点修改。用cdq分治维护一下即可。

查询以 $(a,b)$ 为左下角，$(c,d)$ 为右上角的矩形内的点的数量时，可以差分。设 $g(x,y)$ 表示 $(x,y)$ 左下角内点的数量，则以 $(a,b)$ 为左下角，$(c,d)$ 为右上角的矩形内的点的数量 $= g(c,d) - g(a - 1,d) - g(c,b - 1) + g(a - 1,b - 1)$。

总复杂度 $O(q \log^2 q)$。

本题代码我写丑了，cdq分治只需处理 $5 \times 10^5$ 个事件即可，我写的代码要处理 $9 \times 10^5$ 个事件，最后压着 $1$ 秒跑过的。不过就算处理 $5 \times 10^5$ 个数也快不到哪去，再加上cdq分治常数也不小，希望洛谷能开大时限。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

int read(){
	int k = 0,f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-') f = -1;
		c = getchar();
	}
	while('0' <= c && c <= '9'){
		k = k * 10 + c - '0';
		c = getchar();
	}
	return k * f;
}

const int N = 1e5 + 10;

struct node{
	int a,b,id,w;
}q[9 * N];

int n,m,Q,ans1,ans[N],qlen,pos[N];
pair<int,int> a[N];

namespace treap{
	struct node{
		int ls,rs,fa,h,r;
	}t[N * 5];
	int tlen,root[N];
	set<pair<int,int> > s[N];
	mt19937 rnd(12345);
	int add(int h,int x){
		tlen++;
		t[tlen].h = h;
		t[tlen].r = rnd();
		s[x].insert(make_pair(h,tlen));
		return tlen;
	}
	void pushup(int id){
		if(t[id].ls) t[t[id].ls].fa = id;
		if(t[id].rs) t[t[id].rs].fa = id;
	}
	void build(){
		for(int i = 1;i <= n;i++){
			root[i] = add(0,i);
			t[root[i]].r = -1;
			t[root[i]].fa = root[i];
		}
	}
	int find(int id){
		if(t[id].fa == id) return id;
		return find(t[id].fa);
	}
	pair<int,int> split(int id,int h){
		if(!id) return make_pair(0,0);
		if(t[id].h <= h){
			pair<int,int> ans = split(t[id].rs,h);
			t[id].rs = ans.first;
			ans.first = id;
			pushup(id);
			return ans;
		}else{
			pair<int,int> ans = split(t[id].ls,h);
			t[id].ls = ans.second;
			ans.second = id;
			pushup(id);
			return ans;
		}
	}
	int merge(int id1,int id2){
		if(!id1) return id2;
		if(!id2) return id1;
		if(t[id1].r < t[id2].r){
			t[id1].rs = merge(t[id1].rs,id2);
			pushup(id1);
			return id1;
		}else{
			t[id2].ls = merge(id1,t[id2].ls);
			pushup(id2);
			return id2;
		}
	}
	pair<int,int> insert(int h,int x){
		set<pair<int,int> >::iterator it;
		it = s[x].lower_bound(make_pair(h,0));
		int id1 = (*(--it)).second;
		it = s[x + 1].lower_bound(make_pair(h,0));
		int id2 = (*(--it)).second;
		int fa1 = find(id1);
		int fa2 = find(id2);
		pair<int,int> ans1 = split(root[fa1],h);
		pair<int,int> ans2 = split(root[fa2],h);
		root[fa1] = merge(merge(ans1.first,add(h,x + 1)),ans2.second);
		root[fa2] = merge(merge(ans2.first,add(h,x)),ans1.second);
		return make_pair(fa1,fa2);
	}
	pair<int,int> del(int h,int x){
		set<pair<int,int> >::iterator it;
		it = s[x].lower_bound(make_pair(h,0));
		int id1 = (*it).second;
		it = s[x + 1].lower_bound(make_pair(h,0));
		int id2 = (*it).second;
		int fa1 = find(id1);
		int fa2 = find(id2);
		pair<int,int> ans1 = split(root[fa1],h);
		pair<int,int> ans2 = split(root[fa2],h);
		pair<int,int> ans3 = split(ans1.first,h - 1);
		pair<int,int> ans4 = split(ans2.first,h - 1);
		root[fa1] = merge(ans3.first,ans2.second);
		root[fa2] = merge(ans4.first,ans1.second);
		s[x].erase(make_pair(h,id1));
		s[x + 1].erase(make_pair(h,id2));
		return make_pair(fa1,fa2);
	}
}

namespace BIT{
	int t[N];
	int lowbit(int x){
		return x & -x;
	}
	void add(int x,int k){
		for(;x <= n;x += lowbit(x)){
			t[x] += k;
		}
	}
	int query(int x){
		int ans = 0;
		for(;x;x -= lowbit(x)){
			ans += t[x];
		}
		return ans;
	}
	void clear(){
		memset(t,0,sizeof(t));
	}
}

namespace cdq{
	void work(int l,int r){
		if(l == r) return;
		int mid = (l + r) >> 1;
		work(l,mid);
		work(mid + 1,r);
		int it1 = l,it2 = mid + 1;
		vector<node> v;
		while(it1 <= mid || it2 <= r){
			if(it2 > r || (it1 <= mid && q[it1].a <= q[it2].a)){
				v.push_back(q[it1]);
				if(!q[it1].id){
					BIT::add(q[it1].b,q[it1].w);
				}
				it1++;
			}else{
				v.push_back(q[it2]);
				if(q[it2].id){
					ans[q[it2].id] += q[it2].w * BIT::query(q[it2].b);
				}
				it2++;
			}
		}
		it1 = l,it2 = mid + 1;
		while(it1 <= mid || it2 <= r){
			if(it2 > r || (it1 <= mid && q[it1].a < q[it2].a)){
				if(!q[it1].id){
					BIT::add(q[it1].b,-q[it1].w);
				}
				it1++;
			}else{
				it2++;
			}
		}
		for(int i = 0;i < v.size();i++){
			q[l + i] = v[i];
		}
	}
}

signed main(){
	n = read(),m = read(),Q = read();
	
	for(int i = 1;i <= n;i++){
		pos[i] = i;
	}
	
	treap::build();
	
	for(int i = 1;i <= m;i++){
		a[i].first = read(),a[i].second = read();
	}
	
	sort(a + 1,a + 1 + m);
	
	for(int i = 1;i <= m;i++){
		pair<int,int> ans = treap::insert(a[i].first,a[i].second);
		swap(pos[ans.first],pos[ans.second]);
	}
	
	for(int i = 1;i <= n;i++){
		q[++qlen] = {pos[i],i,0,1};
		BIT::add(pos[i],1);
		ans1 += i - BIT::query(pos[i]);
	}
	
	BIT::clear();
	
	for(int i = 1;i <= Q;i++){
		string s;
		cin >> s;
		int h = read(),x = read();
		pair<int,int> an;
		if(s[0] == 'A'){
			an = treap::insert(h,x);
		}else{
			an = treap::del(h,x);
		}
		if(an.first > an.second) swap(an.first,an.second);
		q[++qlen] = {pos[an.first],an.first,0,-1};
		q[++qlen] = {pos[an.second],an.second,0,-1};
		swap(pos[an.first],pos[an.second]);
		if(pos[an.first] > pos[an.second]){
			ans[i] = 1;
			q[++qlen] = {pos[an.first],an.second,i,2};
			q[++qlen] = {pos[an.second] - 1,an.second,i,-2};
			q[++qlen] = {pos[an.first],an.first - 1,i,-2};
			q[++qlen] = {pos[an.second] - 1,an.first - 1,i,2};
		}else{
			ans[i] = -1;
			q[++qlen] = {pos[an.second],an.second,i,-2};
			q[++qlen] = {pos[an.first] - 1,an.second,i,2};
			q[++qlen] = {pos[an.second],an.first - 1,i,2};
			q[++qlen] = {pos[an.first] - 1,an.first - 1,i,-2};
		}
		q[++qlen] = {pos[an.first],an.first,0,1};
		q[++qlen] = {pos[an.second],an.second,0,1};
	}
    
	cdq::work(1,qlen);
	
	for(int i = 1;i <= Q;i++){
		ans1 += ans[i];
		cout << ans1 << endl;
	}
	
	return 0;
}
```
