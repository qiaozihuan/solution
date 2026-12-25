[题目传送门](https://www.luogu.com.cn/problem/P9801)

# 思路

这道题很水，一眼线段树。我们维护一根时间轴，其中区间 $[l,r]$ 维护两个值 $sum$ 和 $end$，代表在这个区间中所有士兵的总时间数以及最后这个区间的最后一个士兵拜访完的结束时间，那么考虑怎么合并区间。

假设 $lsum$、$rsum$、$lend$、$rend$ 分别代表左儿子的 $sum$，右儿子的 $sum$，左儿子的 $end$，右儿子的 $end$。那么：

+ 考虑 $sum$ 的转移\
	不用质疑，$sum=lsum+rsum$

+ 考虑 $end$ 的转移\
	整个区间的结束时间分为两种：
	1. 左区间的结束位置过远，其他的士兵只能排在左区间最后一个士兵拜访完的后面。此时的结束时间为 $lend+rsum$。
    2. 左区间不够远，只能让其中一些士兵（可以为 $0$）后退，此时并不影响最后一个士兵的拜访，所以结束时间就是原本右区间的结束时间，即 $rend$。

然后，就结束了。

# 代码
```cpp
#include<bits/stdc++.h>
#define int long long
const int MAXN = 3e5+10;
using namespace std;
class SegmentTree{
	private:
		struct something{
			int sum;
			int end;
		};
		something merge(something a,something b){
			something ans;
			ans.sum = a.sum+b.sum;
			ans.end = max(a.end+b.sum,b.end);
			return ans;
		}
		struct segmenttree{
			int l,r,len;
			something a;
		}tree[MAXN<<3];
		bool is_son(int k){
			return (tree[k].l==tree[k].r);
		}
		void pushup(int k){
			if(is_son(k)) return;
			tree[k].a = merge(tree[k*2].a,tree[k*2+1].a);
		}
	public:
		void build(int k,int l,int r){
			tree[k].l = l;
			tree[k].r = r;
			tree[k].len = r-l+1;
			if(l==r){
				return;
			}
			int mid = (l+r)>>1;
			build(k*2,l,mid);
			build(k*2+1,mid+1,r);
		}
		void add(int k,int a,int b){
			if(tree[k].l>a||tree[k].r<a) return;
			if(tree[k].l==a&&tree[k].r==a){
				tree[k].a.sum = b;
				tree[k].a.end = a+b; 
				return;
			}
			add(k*2,a,b);
			add(k*2+1,a,b);
			pushup(k);
		}
		void reset(int k,int a){
			if(tree[k].l>a||tree[k].r<a) return;
			if(tree[k].l==a&&tree[k].r==a){
				tree[k].a.sum = 0;
				tree[k].a.end = 0; 
				return;
			}
			reset(k*2,a);
			reset(k*2+1,a);
			pushup(k);
		}
		something ask(int k,int a){
			if(tree[k].l>a) return {0,0};
			if(tree[k].r<=a){
				return tree[k].a;
			}
			auto ans = merge(ask(k*2,a),ask(k*2+1,a));
			pushup(k);
			return ans;
		}
}t;
int n;
char op[10];
int mp[MAXN];
signed main(){
	scanf("%lld",&n);
	t.build(1,1,1e6+10);
	for(int i = 1;i<=n;i++){
		int x,y;
		scanf("%s%lld",op,&x);
		if(op[0]=='?'){
			printf("%lld\n",max(0ll,t.ask(1,x).end-x));
		}else if(op[0]=='+'){
			scanf("%lld",&y);
			t.add(1,x,y);
			mp[i] = x;
		}else{
			t.reset(1,mp[x]);
		}
	}
	return 0;
}
```
