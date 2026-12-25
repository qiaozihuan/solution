这是一道~~可癌~~的~~毒瘤~~题。

### 前置知识

- [可持久化线段树（Part 4 要用到）](https://oi.wiki/ds/persistent-seg/)
- [字符串哈希（哈希同理）（Part 2、3、4 要用到）](https://oi.wiki/string/hash/)
- [二分（Part 3 要用到）](https://oi.wiki/basic/binary/)
- [离散化（都要用）](https://oi.wiki/misc/discrete/)

### 思路

先把数离散化再说。

#### Part 1 抄作业抄错了，还被发现了

直接暴力即可，时间复杂度 $O(nm \log n)$。

#### Part 2 抄作业抄错了，没被发现

预处理哈希前缀，对比函数时二分第一个不一样的位置，时间复杂度 $O(nm)$。

#### Part 3 抄作业抄对了，但差点被发现了

发现主席树可以存储哈希、单点修改、区间查询，维护哈希前缀的换成主席树后时间复杂度 $O(m \log m \log^{2} n)$，虽然能过，但是我们爱~~卡常~~学习，所以发现了更好的方法。

#### Part 4 抄作业抄对了，没被发现

直接使用主席树上二分，如果左儿子不相等去左儿子，否则去右儿子，时间复杂度 $O(m \log m \log n)$。

### Code

```cpp
#include<iostream>
#include<algorithm>
#define int long long
using namespace std;
const int N = 5e5 + 10,mod = 998244353;
struct opt{
	int p,x;
} ops[N];
int n,m,dat[N],power[N],o[N * 2],maxn,ans[N];
namespace SegmentTree{
	struct node{
		int l_son,r_son,hash;
	} tri[20000005];
	int root[N],cnt;
	int merge(int hash_a,int hash_b,int len_b){
		return (hash_a * power[len_b] + hash_b) % mod;
	}
	int build(int l,int r){
		int p = ++cnt;
		if(l == r){
			tri[p].hash = dat[l];
			return p;
		}
		int mid = (l + r) >> 1;
		tri[p].l_son = build(l,mid);
		tri[p].r_son = build(mid + 1,r);
		tri[p].hash = merge(tri[tri[p].l_son].hash,tri[tri[p].r_son].hash,r - mid);
		return p;
	}
	int update(int pre,int l,int r,int pos,int val){
		int p = ++cnt;
		tri[p] = tri[pre];
		if(l == r){
			tri[p].hash = val;
			return p;
		}
		int mid = (l + r) >> 1;
		if(pos <= mid){
			tri[p].l_son = update(tri[pre].l_son,l,mid,pos,val);
		}else{
			tri[p].r_son = update(tri[pre].r_son,mid + 1,r,pos,val);
		}
		tri[p].hash = merge(tri[tri[p].l_son].hash,tri[tri[p].r_son].hash,r - mid);
		return p;
	}
	pair<int,int> query(int ap,int bp,int l,int r){
		if(tri[ap].hash == tri[bp].hash){
			return {0,0};
		}
		if(l == r){
			return {tri[ap].hash,tri[bp].hash};
		}
		int mid = (l + r) >> 1;
		if(tri[tri[ap].l_son].hash == tri[tri[bp].l_son].hash){
			return query(tri[ap].r_son,tri[bp].r_son,mid + 1,r);
		}else{
			return query(tri[ap].l_son,tri[bp].l_son,l,mid);
		}
	}
}
bool cmp(int a,int b){
	pair<int,int> hash = SegmentTree::query(SegmentTree::root[a],SegmentTree::root[b],1,n);
	int hash_a = hash.first,hash_b = hash.second;
	if(hash_a == hash_b){
		return a < b;
	}
	return hash_a < hash_b;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin >> n >> m;
	for(int i = 1;i <= n;i ++){
		cin >> dat[i];
		o[i] = dat[i];
	}
	for(int i = 1;i < m;i ++){
		cin >> ops[i].p >> ops[i].x;
		o[i + n] = ops[i].x;
	}
	sort(o + 1,o + n + m);
	maxn = unique(o + 1,o + n + m) - o - 1;
	power[0] = 1;
	for(int i = 1;i <= n;i ++){
		power[i] = (power[i - 1] * maxn) % mod;
	}
	for(int i = 1;i <= n;i ++){
		dat[i] = lower_bound(o + 1,o + maxn + 1,dat[i]) - o;
	}
	SegmentTree::root[1] = SegmentTree::build(1,n);
	for(int i = 1;i < m;i ++){
		ops[i].x = lower_bound(o + 1,o + maxn + 1,ops[i].x) - o;
		SegmentTree::root[i + 1] = SegmentTree::update(SegmentTree::root[i],1,n,ops[i].p,ops[i].x);
	}
	for(int i = 1;i <= m;i ++){
		ans[i] = i;
	}
	sort(ans + 1,ans + m + 1,cmp);
	for(int i = 1;i <= m;i ++){
		cout << ans[i] << " ";
	}
	return 0;
}
```
