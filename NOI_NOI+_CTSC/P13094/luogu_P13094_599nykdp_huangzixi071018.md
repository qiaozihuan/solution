# 做法：

首先，我们要找到一个点 $i$ 左边第一个不满足条件的点和右边第一个不满足的点，这样就可以得到每个点合法的区间了，设为 $l_i$ 和 $r_i$。

这是一个三维偏序问题，可以使用分治解决。

题目就变成了一个区间包含的问题。对于询问区间 $L$ 到 $R$。求满足 $L \le i \le R$ 和 $l_i \le L$ 和 $r_i \ge R$ 的点的个数。

转变一下，也就是求 $l_i \le L \le i$ 和 $i \le R \le r_i$ 的个数，可以用扫描线解决。

# 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5,M=1e6+1;
vector<pair<int,int>>g[N],e[N];
int ans[N];
struct node{
	int x,y,id;
}a[N];
struct lls{
	int l,r;
}b[N];
bool cmp(node x,node y){
	return x.x>y.x;
}
struct T1{
	int tree[N];
	int lowbit(int x){
		return x&(-x);
	}
	void add(int x,int y){
		for(int i=x;i<=M;i+=lowbit(i)){
			tree[i]=max(tree[i],y);
		}
	}
	int query(int x){
		int res=0;
		for(int i=x;i>=1;i-=lowbit(i)){
			res=max(res,tree[i]);
		}
		return res;
	}
	void clear(int x){
		for(int i=x;i<=M;i+=lowbit(i)){
			tree[i]=0;
		}
	}
}t1;
struct T2{
	int tree[N];
	int lowbit(int x){
		return x&(-x);
	}
	void add(int x,int y){
		for(int i=x;i<=M;i+=lowbit(i)){
			tree[i]=min(tree[i],y);
		}
	}
	int query(int x){
		int res=N;
		for(int i=x;i>=1;i-=lowbit(i)){
			res=min(res,tree[i]);
		}
		return res;
	}
	void clear(int x){
		for(int i=x;i<=M;i+=lowbit(i)){
			tree[i]=N;
		}
	}
	void init(){
		for(int i=0;i<=M;i++){
			tree[i]=N;
		}
	}
}t2;
struct T3{
	int tree[N];
	int lowbit(int x){
		return x&(-x);
	}
	void add(int x,int y){
		for(int i=x;i<=M;i+=lowbit(i)){
			tree[i]+=y;
		}
	}
	int query(int x){
		int res=0;
		for(int i=x;i>=1;i-=lowbit(i)){
			res+=tree[i];
		}
		return res;
	}
}t3;
void cdq(int l,int r){
	if(l==r)return ;
	int mid=(l+r)/2;
	cdq(l,mid);
	cdq(mid+1,r);
	sort(a+l,a+1+mid,cmp);
	sort(a+1+mid,a+1+r,cmp);
	int j=l;
	for(int i=mid+1;i<=r;i++){
		while(j<=mid&&a[j].x>=a[i].x){
			t1.add(M-a[j].y+1,a[j].id);
			j++;
		}
		int h=t1.query(M-a[i].y+1),id=a[i].id;
		if(h!=N){
			b[id].l=max(b[id].l,h);
		}
	}
	for(int i=l;i<j;i++){
		t1.clear(M-a[i].y+1);
	}
	j=mid+1;
	for(int i=l;i<=mid;i++){
		while(j<=r&&a[j].x>=a[i].x){
			t2.add(M-a[j].y+1,a[j].id);
			j++;
		}
		int h=t2.query(M-a[i].y+1),id=a[i].id;
		if(h!=N){
			b[id].r=min(b[id].r,h);
		}
	}
	for(int i=mid+1;i<j;i++){
		t2.clear(M-a[i].y+1);
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	t2.init();
	int n,q;
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i].x;
		a[i].x++;
		a[i].id=i;
		b[i]={0,n+1};
	}
	for(int i=1;i<=n;i++){
		cin>>a[i].y;
		a[i].y++;
	}
	cdq(1,n);
	for(int i=1;i<=n;i++){
		b[i].l++;
		b[i].r--;
		e[b[i].l].push_back(make_pair(i,1));
		e[i+1].push_back(make_pair(i,-1));
	}
	for(int i=1;i<=q;i++){
		int l,r;
		cin>>l>>r;
		g[l].push_back(make_pair(r,i));
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<e[i].size();j++){
			int p=e[i][j].first,o=e[i][j].second;
			t3.add(p,o);
			t3.add(b[p].r+1,-o);
		}
		for(int j=0;j<g[i].size();j++){
			int p=g[i][j].first,id=g[i][j].second;
			ans[id]=t3.query(p);
		}
	}
	for(int i=1;i<=q;i++){
		cout<<ans[i]<<"\n";
	}
	return 0;
}
```
