来一个李超线段树维护最小值和次小值的解法。

## 思路
很典型的 $dp$，记 $a_i$ 为前缀和，$f_i$ 表示考虑前 $i$ 个的最小值，$g_i$ 表示考虑前 $i$ 个的次小值，转移显然：
$$f_i=\min_{j=0}^{j<i}f_j+(a_i-a_j-l)^2$$
记上面式子的次小值为 $se$：
$$g_i=\min(\min_{j=0}^{j<i}g_j+(a_i-a_j-l)^2,se)$$
和普通斜率优化相比，这题要维护次小值，正解的维护四个凸包我显然没学会，考虑李超线段树，先转换为直线的表达式：
$$f_i=\min_{j=0}^{j<i}f_j+a_j^2-2a_j(a_i-l)+(a_i-l)^2$$
下标为 $a_i-l$，由于 $a_i$ 递增，所以离散化后的下标直接是 $i$。

现在只要维护两颗树 $Tree\ f$ 和 $Tree\ g$，其中 $g$ 就是普通的李超树维护最小值，而 $f$ 需要维护次小值，这里讲一下怎么写。

每个节点都维护一个最小值 $mn$，以及次小值 $se$。递归方法和普通的李超树差不多，在新加线段完全更劣时可以直接返回，但是在新加线段完全更优时不能直接替换，因为无法保证剩下两条线段对子树的影响（但这样可能双侧递归复杂度好像不对？~~证不来，反正这题能过~~），其余处理方法都一样，对比在中点和最优次优的关系，修改写法如下：
```
void updatef(int p,int l,int r,int i){
	if(w(i,l)>=w(se[p],l) && w(i,r)>=w(se[p],r) && w(i,l)>=w(mn[p],l) && w(i,r)>=w(mn[p],r)) return;
	if(w(i,mid)<w(mn[p],mid)) swap(mn[p],se[p]),swap(mn[p],i);
	else if(w(i,mid)<w(se[p],mid)) swap(se[p],i);
	if(w(i,l)<max(w(mn[p],l),w(se[p],l))) updatef(ls,l,mid,i);
	if(w(i,r)<max(w(mn[p],r),w(se[p],r))) updatef(rs,mid+1,r,i);
}
```
查询的话从子树中取出的最优次优以及当前节点的最优次优，取最小的两个返回，直接排序即可，写法如下：
```
int tp[4];
pii queryf(int p,int l,int r,int x){
	if(l==r) return {w(mn[p],x),w(se[p],x)};
	pii tmp;
	if(x<=mid) tmp=queryf(ls,l,mid,x);
	else tmp=queryf(rs,mid+1,r,x);
	tp[0]=tmp.first,tp[1]=tmp.second;
	tp[2]=w(mn[p],x),tp[3]=w(se[p],x);
	sort(tp,tp+4);
	return {tp[0],tp[1]};
}
```
最后是一些细节问题，如果初始的 $mn,se$ 都设成 $0$ 的话会挂，因为是从小到大排序，前二如果都是 $0$ 就找不到真的次优解了，所以将初始全部设成一条截距 $inf$ 的线段 $n+1$，只把节点 $1$ 初始成 $0$，这样可以保证 $0$ 的转移，也不会丢失次优解，李超树以及 $dp$ 的初始化如下：
```
	for(int i=1;i<=(n<<2);i++) mn[i]=n+1,se[i]=n+1;
	mn[1]=f[0]=0,g[0]=g[1]=f[n+1]=inf;
```
剩下的都简单了，直接看代码吧。

## 代码
注意开 `long long`，以及一些细节。
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair <int,int>
using namespace std;
const int N=2e5+10,inf=1e18;
int n,l,a[N];
int f[N],g[N];
#define ls (p<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
// Tree f
int wf(int i,int x){
	return f[i]+a[i]*a[i]-2*a[i]*(a[x]-l);
}
int mn[N<<2],se[N<<2];
#define w wf
void updatef(int p,int l,int r,int i){
	if(w(i,l)>=w(se[p],l) && w(i,r)>=w(se[p],r) && w(i,l)>=w(mn[p],l) && w(i,r)>=w(mn[p],r)) return;
	if(w(i,mid)<w(mn[p],mid)) swap(mn[p],se[p]),swap(mn[p],i);
	else if(w(i,mid)<w(se[p],mid)) swap(se[p],i);
	if(w(i,l)<max(w(mn[p],l),w(se[p],l))) updatef(ls,l,mid,i);
	if(w(i,r)<max(w(mn[p],r),w(se[p],r))) updatef(rs,mid+1,r,i);
}
int tp[4];
pii queryf(int p,int l,int r,int x){
	if(l==r) return {w(mn[p],x),w(se[p],x)};
	pii tmp;
	if(x<=mid) tmp=queryf(ls,l,mid,x);
	else tmp=queryf(rs,mid+1,r,x);
	tp[0]=tmp.first,tp[1]=tmp.second;
	tp[2]=w(mn[p],x),tp[3]=w(se[p],x);
	sort(tp,tp+4);
	return {tp[0],tp[1]};
}
#undef w
// Tree g
int wg(int i,int x){
	return g[i]+a[i]*a[i]-2*a[i]*(a[x]-l);
}
int t[N<<2];
#define w wg
void updateg(int p,int l,int r,int i){
	if(w(i,l)>=w(t[p],l) && w(i,r)>=w(t[p],r)) return;
	if(w(i,l)<w(t[p],l) && w(i,r)<w(t[p],r)) return t[p]=i,void();
	if(w(i,mid)<w(t[p],mid)) swap(t[p],i);
	if(w(i,l)<w(t[p],l)) updateg(ls,l,mid,i);
	if(w(i,r)<w(t[p],r)) updateg(rs,mid+1,r,i);
}
int queryg(int p,int l,int r,int x){
	if(l==r) return w(t[p],x);
	if(x<=mid) return min(w(t[p],x),queryg(ls,l,mid,x));
	else return min(w(t[p],x),queryg(rs,mid+1,r,x));
}
#undef w
#undef ls
#undef rs
#undef mid
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>l;
	for(int i=1;i<=n;i++) cin>>a[i],a[i]+=a[i-1];
	for(int i=1;i<=(n<<2);i++) mn[i]=n+1,se[i]=n+1;
	mn[1]=f[0]=0,g[0]=g[1]=f[n+1]=inf;
	for(int i=1;i<=n;i++){
		pii tmp=queryf(1,1,n,i);
		f[i]=tmp.first+(a[i]-l)*(a[i]-l);
		g[i]=min(tmp.second,queryg(1,1,n,i))+(a[i]-l)*(a[i]-l);
		updatef(1,1,n,i);
		cout<<f[i];
		if(i!=1)
			updateg(1,1,n,i),
			cout<<" "<<g[i];
		cout<<"\n";
	}
	return 0;
}

```
