这是一道~~可癌的~~数据结构题。

### 前置知识

- [kdt](https://oi-wiki.org/ds/kdt/)

### 思路

考虑把 $x$ 和 $y$ 当作 $x$ 轴和 $y$ 轴，全都丢进 kdt，然后每个点维护这个点对应的矩阵的左上角和右下角的坐标，如果一个点最小的都不满足条件，就停止，如果都满足条件，就加上当前点的美味值和，再停止，否则就判断当前点满不满足条件，再递归左右子树。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef long long ll;
const int N = 5e4 + 5;
char type;
struct node{
	int x,y,val;
	bool operator < (const node &opt) const {
		if(type == 'x'){
			return x < opt.x;
		}else{
			return y < opt.y;
		}
	}
} dat[N];
int n,Q,x,y,z;
ll ans;
namespace KD_Tree{
	struct node{
		int x,y,ax,ay,bx,by,val,l,r;
		ll sum;
	} tri[N];
	int root;
	void pushup(int p){
		tri[p].sum = tri[tri[p].l].sum + tri[tri[p].r].sum + (ll)(tri[p].val);
		tri[p].ax = tri[p].x;
		tri[p].ay = tri[p].y;
		tri[p].bx = tri[p].x;
		tri[p].by = tri[p].y;
		if(tri[p].l != 0){
			tri[p].ax = min(tri[p].ax,tri[tri[p].l].ax);
			tri[p].ay = min(tri[p].ay,tri[tri[p].l].ay);
			tri[p].bx = max(tri[p].bx,tri[tri[p].l].bx);
			tri[p].by = max(tri[p].by,tri[tri[p].l].by);
		}
		if(tri[p].r != 0){
			tri[p].ax = min(tri[p].ax,tri[tri[p].r].ax);
			tri[p].ay = min(tri[p].ay,tri[tri[p].r].ay);
			tri[p].bx = max(tri[p].bx,tri[tri[p].r].bx);
			tri[p].by = max(tri[p].by,tri[tri[p].r].by);
		}
	}
	int build(int l,int r,char d){
		if(l > r){
			return 0;
		}
		int mid = (l + r) >> 1;
		type = d;
		nth_element(dat + l,dat + mid,dat + r + 1);
		tri[mid].x = dat[mid].x;
		tri[mid].y = dat[mid].y;
		tri[mid].val = dat[mid].val;
		tri[mid].l = build(l,mid - 1,(d == 'x' ? 'y' : 'x'));
		tri[mid].r = build(mid + 1,r,(d == 'x' ? 'y' : 'x'));
		pushup(mid);
		return mid;
	}
	bool check(int a,int b){
		return 1ll * a * x + 1ll * b * y < 1ll * z;
	}
	void query(int p){
		if(p == 0){
			return;
		}
		int cnt = 0;
		cnt += check(tri[p].ax,tri[p].ay);
		cnt += check(tri[p].ax,tri[p].by);
		cnt += check(tri[p].bx,tri[p].ay);
		cnt += check(tri[p].bx,tri[p].by);
		if(cnt == 4){
			ans += tri[p].sum;
			return;
		}
		if(cnt == 0){
			return;
		}
		if(check(tri[p].x,tri[p].y) == true){
			ans += tri[p].val;
		}
		query(tri[p].l);
		query(tri[p].r);
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> Q;
	for(int i = 1;i <= n;i ++){
		cin >> dat[i].x >> dat[i].y >> dat[i].val;
	}
	KD_Tree::root = KD_Tree::build(1,n,'x');
	while(Q --){
		cin >> x >> y >> z;
		ans = 0;
		KD_Tree::query(KD_Tree::root);
		cout << ans << "\n";
	}
	return 0;
}
```
