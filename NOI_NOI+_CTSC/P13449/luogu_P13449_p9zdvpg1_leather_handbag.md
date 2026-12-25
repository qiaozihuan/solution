## 思路




和平面最近点对一样，考虑~~人类智慧~~分治。

本题应该是专门 huck 了人类智慧，导致其无法通过，于是考虑分治。

对于分治到的一层区间，左右两边的答案在上一层已经求出来了，我们只考虑三个点一部分在左，一部分在右的情况。

对于一个三角形，它的两边之和大于第三边，也就是任意一边一定小于周长的一半，我们可以以这个为限制，像求平面最近点对一样缩成一个极小的范围，范围内的点最多有 $32$ 个，通过每个点的剪枝可以把常数忽略，可以枚举范围内所有点组成三角形的状态。

本题把数据开到了 $10^7$ 级别，如果在分治过程中归并排序，用 $O(n\log n)$ 的时间复杂度过应该会比较轻松，直接排序 $O(n\log^2 n)$ 可能会被卡常，需要一些剪枝。

## 代码
```cpp
int n,T,cnt;
struct node{int x,y;}a[N];vector<node> v;
bool cmpx(node a,node b){return a.x<b.x;}
bool cmpy(node a,node b){return a.y<b.y;}
int f(int x){return x*x;}
double dis(node a,node b){return sqrt(f(a.x-b.x)+f(a.y-b.y));}
double solve(int l,int r){
	if(r-l+1<3) return 1e18;
	int mid=(l+r)>>1;
	double ans=min(solve(l,mid),solve(mid+1,r));
	v.clear();
	rep(i,l,r) if(abs(a[i].x-a[mid].x)<ans/2) v.pb(a[i]);
	sort(all(v),cmpy);int m=v.size()-1;
	rep(i,0,m)rep(j,i+1,m)if(v[j].y-v[i].y<ans/2)rep(k,j+1,m)if(v[k].y-v[i].y<ans/2)
			ans=min(ans,dis(v[i],v[j])+dis(v[j],v[k])+dis(v[k],v[i]));else break;else break;
	return ans;
}
void slove(){
	read(n);
	rep(i,1,n) read(a[i].x,a[i].y);
	sort(a+1,a+n+1,cmpx);
	cout<<"Case #"<<++cnt<<": "<<keep(6)<<solve(1,n)<<"\n";
}
signed main(){
    read(T);
	while(T--) slove();
    return 0;
}
```
