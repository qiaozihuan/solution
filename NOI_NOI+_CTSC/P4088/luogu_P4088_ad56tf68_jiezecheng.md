扫描线比较板的一道题。
## 题目大意
$n$ 个弹射装置，满足当在 $x_i$ 时可以花费 $t_i$ 时间弹射至 $y_i$。

$Q$ 个询问，问从 $a_i$ 将物品运到 $b_i$ 的时间，至多用一次弹射装置。

行走 $1$ 单位距离花费 $1$ 单位时间。

## 思路
首先，对于第 $i$ 个询问，使用第 $j$ 个弹射装置所花费的时间为 $|a_i-x_j|+t_j+|b_i-y_j|$。

即从 $a_i$ 走到 $x_j$，从 $x_j$ 弹射至 $y_j$，再从 $y_j$ 走到 $b_i$。

对于第 $i$ 个询问，答案就是：

$$
\min \left(|a_i-b_i|,\min_{j=1}^n\left(|a_i-x_j|+|b_i-y_j|+t_j\right) \right )
$$

绝对值是一个很难直接处理的运算，因为其实际上是两种情况，我们可以通过**分类讨论**将绝对值拆开。

| 情况  | 表达式  |
|:-:|:-:|
| $a_i\ge x_j,b_i\ge y_j$  | $a_i+b_i+t_j-x_j-y_j$  |
| $a_i< x_j,b_i\ge y_j$  | $-a_i+b_i+t_j+x_j-y_j$  |
| $a_i\ge x_j,b_i< y_j$  | $a_i-b_i+t_j-x_j+y_j$  |
| $a_i< x_j,b_i< y_j$  | $-a_i-b_i+t_j+x_j+y_j$  |

看到有两个条件，求一个表达式的最小值，可以联想到二位数点，所以我们通过**扫描线**来维护。

其中前 $2$ 项可以放到统计答案中去，这样维护的信息就只与 $j$ 有关了。

不要忘了离散化哦！

剩下的就是扫描线板子了，不会可以出门左转[【模板】离线二维数点](https://www.luogu.com.cn/problem/P10814)。

我的代码比较冗长。
:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=4e5+5;
const int inf=1e10+7;
struct leaf{
	int l,r;
	int minv[2][2];
}tree[N<<2];
#define lrt rt<<1
#define rrt rt<<1|1
void pushup(int rt){
	tree[rt].minv[0][0]=min(tree[lrt].minv[0][0],tree[rrt].minv[0][0]);
	tree[rt].minv[0][1]=min(tree[lrt].minv[0][1],tree[rrt].minv[0][1]);
	tree[rt].minv[1][0]=min(tree[lrt].minv[1][0],tree[rrt].minv[1][0]);
	tree[rt].minv[1][1]=min(tree[lrt].minv[1][1],tree[rrt].minv[1][1]);
}
void build(int rt,int l,int r){
	tree[rt].l=l,tree[rt].r=r;
	tree[rt].minv[0][0]=inf,tree[rt].minv[0][1]=inf;
	tree[rt].minv[1][0]=inf,tree[rt].minv[1][1]=inf;
	if(l==r) return;
	int mid=(l+r)>>1;
	build(lrt,l,mid);build(rrt,mid+1,r);
}
void update(int rt,int pos,bool op1,bool op2,int val){
	if(tree[rt].l==tree[rt].r){
		tree[rt].minv[op1][op2]=min(tree[rt].minv[op1][op2],val);
		return;
	}
	int mid=(tree[rt].l+tree[rt].r)>>1;
	if(pos<=mid) update(lrt,pos,op1,op2,val);
	else update(rrt,pos,op1,op2,val);
	pushup(rt);
}
bool Inrange(int l,int r,int L,int R){
	return (L<=l and r<=R);
}
int query(int rt,int ql,int qr,bool op1,bool op2){
	if(Inrange(tree[rt].l,tree[rt].r,ql,qr)){
		return tree[rt].minv[op1][op2];
	}
	int mid=(tree[rt].l+tree[rt].r)>>1;
	int res=inf;
	if(ql<=mid) res=min(res,query(lrt,ql,qr,op1,op2));
	if(qr>mid) res=min(res,query(rrt,ql,qr,op1,op2));
	return res;
}
struct Weighted_Ejector{
	int x,y;
	int val[2][2];
}a[N];
vector<int> add[N];
int lsh[N],cnt;
struct Query{
	int a,b;
}q[N];
int ans[N][2][2];
int fans[N];
vector<int> resp[N];
signed main(){
	int n,Q;
	cin>>n>>Q;
	for(int i=1;i<=n;i++){
		int x,y,t;
		cin>>x>>y>>t;
		lsh[++cnt]=x,lsh[++cnt]=y;
		a[i].x=x,a[i].y=y;
		a[i].val[0][0]=t-x-y;
		a[i].val[0][1]=t-x+y;
		a[i].val[1][0]=t+x-y;
		a[i].val[1][1]=t+x+y;
	}
	for(int i=1;i<=Q;i++){
		cin>>q[i].a>>q[i].b;
		lsh[++cnt]=q[i].a,lsh[++cnt]=q[i].b;
		fans[i]=abs(q[i].a-q[i].b);
		ans[i][0][0]= q[i].a+q[i].b;
		ans[i][1][0]=-q[i].a+q[i].b;
		ans[i][0][1]= q[i].a-q[i].b;
		ans[i][1][1]=-q[i].a-q[i].b;
	}
	sort(lsh+1,lsh+cnt+1);
	cnt=unique(lsh+1,lsh+cnt+1)-lsh-1;
	for(int i=1;i<=n;i++){
		a[i].x=lower_bound(lsh+1,lsh+cnt+1,a[i].x)-lsh;
		a[i].y=lower_bound(lsh+1,lsh+cnt+1,a[i].y)-lsh;
	}
	for(int i=1;i<=Q;i++){
		q[i].a=lower_bound(lsh+1,lsh+cnt+1,q[i].a)-lsh;
		q[i].b=lower_bound(lsh+1,lsh+cnt+1,q[i].b)-lsh;
	}
	int tot=2*n+2*Q;
	for(int i=1;i<=n;i++) add[a[i].x].push_back(i);
	for(int i=1;i<=Q;i++) resp[q[i].a].push_back(i);
	build(1,1,tot);
	for(int i=1;i<=tot;i++){
		for(int j:add[i]) update(1,a[j].y,0,0,a[j].val[0][0]);
		for(int j:resp[i]) ans[j][0][0]+=query(1,1,q[j].b,0,0);
	}
	
	
	build(1,1,tot);
	for(int i=1;i<=tot;i++){
		for(int j:add[i]) update(1,a[j].y,0,1,a[j].val[0][1]);
		for(int j:resp[i]) ans[j][0][1]+=query(1,q[j].b,tot,0,1);
	}
	

	build(1,1,tot);
	for(int i=tot;i>=1;i--){
		for(int j:add[i]) update(1,a[j].y,1,0,a[j].val[1][0]);
		for(int j:resp[i]) ans[j][1][0]+=query(1,1,q[j].b,1,0);
	}
	
	build(1,1,tot);
	for(int i=tot;i>=1;i--){
		for(int j:add[i]) update(1,a[j].y,1,1,a[j].val[1][1]);
		for(int j:resp[i]) ans[j][1][1]+=query(1,q[j].b,tot,1,1);
	}
	
	for(int i=1;i<=Q;i++){
		cout<<min({ans[i][0][0],ans[i][0][1],ans[i][1][0],ans[i][1][1],fans[i]})<<"\n";
	}
}
```
:::

（闲话）
弹射装置 be like：[弹射置物台](https://www.mcmod.cn/item/443069.html)。
