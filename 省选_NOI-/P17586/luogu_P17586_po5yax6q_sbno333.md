看到这个题后我意识到这个 unrated 比赛绝对可以去月赛。

考虑暴力，如何计算单个 $f(i,l,r)$。

一个小球消除气球，遇到 $0$ 气球就向左，否则向右消除下一个没消除的气球。

考虑刻画，我们 $i$ 当前必然吃掉，并且会定方向。

停止必然是因为飞出去，此刻左边或者右边已经打通。

我们考虑是哪里打通，我们发现每次让小球换方向都是 $i$ 左边的 $1$ 和右边的 $0$。

于是哪里走通就是这些东西比大小，谁多谁就能防住。

如果一样就看初始方向。

此外我们考虑对消除掉的不好统计，考虑保留的。

若 $j<i$ 的 $j$ 保留则要求 $j+1$ 到 $i$ 之间的 $1$ 可以打败 $i$ 后面的 $0$。

$j>i$ 同理。

我们考虑固定 $j$，对合法 $i$ 个数计数。

发现合法的 $i$ 必然是后缀。

一个经典的东西是设右边的 $0$ 个数减去左边 $1$ 个数为 $t$，每次 $i$ 向右移动一格 $t$ 减少恰好 $1$。容易分讨证明。

如果不考虑中间的初始方向，那么就是要求 $t$ 变成负数才好，$t$ 初始是右边 $0$ 的个数。

不过我们考虑中间那个怎么合理处理掉，我们可以把中间视作贡献 $0.5$ 或者 $-0.5$，$0$ 就是前者，否则后者。

我们发现这样设计的 $t$ 每次随着 $i$ 移动也恰好改变 $1$。

对负数次数计数就是 $n-j$ 减去初始 $j$ 到 $n$ 中 $0$ 个数。

也就是 $j$ 到 $n$ 中 $1$ 的个数。

也就是说我们需要计算所有真后缀 $1$ 的个数和就是所有 $j$ 的贡献。

而 $j>i$ 则是真前缀的 $0$ 个数，不过如果我们知道总的 $1$ 个数，可以根据真后缀 $1$ 个数知道所有真前缀 $1$，进而得到所有真前缀 $0$ 个数。

我们发现知道总 $1$ 个数，就可以把真后缀转化成后缀。

于是变成了区间所有后缀 $1$ 个数和总体 $1$ 个数查询，区间反转。

DS 维护可以是每个线段树节点维护区间是否反转懒标记，后缀 $1$ 个数和总体 $1$ 个数，后缀 $0$ 个数和总体 $0$ 个数。

下穿反转就是交换 $0$ 和 $1$ 的维护。

上传就是左右儿子后缀和加上右儿子总和乘上左儿子长度。

时间复杂度 $O(n+q\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
bool a[1000009];
struct st{
	int l,r;
	int ans0,sum0;
	int ans1,sum1;
	int laz;
}f[4000009];
void pushup(int t){
	if(f[t].l!=f[t].r){
		f[t].ans0=f[2*t].ans0+f[2*t+1].ans0+f[2*t+1].sum0*(f[2*t].r-f[2*t].l+1);
		f[t].sum0=f[2*t].sum0+f[2*t+1].sum0;
		f[t].ans1=f[2*t].ans1+f[2*t+1].ans1+f[2*t+1].sum1*(f[2*t].r-f[2*t].l+1);
		f[t].sum1=f[2*t].sum1+f[2*t+1].sum1;
	}
}
void pushdown(int t){
	if(f[t].l!=f[t].r){
		if(f[t].laz){
			f[2*t].laz^=1;
			swap(f[2*t].ans0,f[2*t].ans1);
			swap(f[2*t].sum0,f[2*t].sum1);
			f[2*t+1].laz^=1;
			swap(f[2*t+1].ans0,f[2*t+1].ans1);
			swap(f[2*t+1].sum0,f[2*t+1].sum1);
			f[t].laz=0;
		}
	}
}
void build(int t,int l,int r){
	f[t].l=l,f[t].r=r;
	if(l==r){
		f[t].laz=0;
		if(a[l]){
			f[t].ans0=f[t].sum0=0;
			f[t].ans1=f[t].sum1=1;
		}else{
			f[t].ans0=f[t].sum0=1;
			f[t].ans1=f[t].sum1=0;
		}
		return;
	}
	int mid;
	mid=l+r;
	mid>>=1;
	build(2*t,l,mid),build(2*t+1,mid+1,r);
	pushup(t);
}
void cg(int t,int l,int r){
	pushdown(t);
	if(f[t].l==l&&f[t].r==r){
		f[t].laz^=1;
		swap(f[t].ans0,f[t].ans1);
		swap(f[t].sum0,f[t].sum1);
		return;
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(r<=mid){
		cg(2*t,l,r);
	}else if(l>mid){
		cg(2*t+1,l,r);
	}else{
		cg(2*t,l,mid),cg(2*t+1,mid+1,r);
	}
	pushup(t);
}
pair<int,int> query(int t,int l,int r){
	pushdown(t);
	if(f[t].l==l&&f[t].r==r){
		return {f[t].ans1,f[t].sum1};
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(r<=mid){
		return query(2*t,l,r);
	}else if(l>mid){
		return query(2*t+1,l,r);
	}else{
		pair<int,int> x,y;
		x=query(2*t,l,mid),y=query(2*t+1,mid+1,r);
		return {x.first+y.first+y.second*(mid-l+1),x.second+y.second};
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int n,q;
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	build(1,1,n);
	while(q--){
		int op;
		cin>>op;
		if(op==1){
			int l,r;
			cin>>l>>r;
			//for(int i=l;i<=r;i++)a[i]^=1;
			cg(1,l,r);
		}else{
			int ans;
			ans=0;
			int sum;
			sum=0;
			int l,r;
			cin>>l>>r;
			pair<int,int> kk;
			kk=query(1,l,r);
			ans=kk.first,sum=kk.second;
			ans-=sum;
			ans+=(r-l+1)*(r-l)/2-sum*(r-l)+ans;
			cout<<(r-l+1)*(r-l+1)-ans<<"\n";
		}
	}
	return 0;
}
```
