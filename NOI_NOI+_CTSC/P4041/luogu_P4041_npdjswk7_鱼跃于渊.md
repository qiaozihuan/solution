## 做法：    
前 $3$ 个操作很基础，不做讲解，不过注意优先级。  
考虑存储范围怎么搞，其实可以维护区间最小最大值，然后再做区间赋值就行了。  
至于操作 $4$，它与下标相关，看起来不太好搞。但可以注意到对于一个有序序列来说，这些操作都不会改变其有序性，所以直接把原数列排序之后搞。  
怎么搞呢，设 $a$ 为排序后的数列，$x$ 为要乘的数，$mn$ 为区间最小值，$mx$ 为区间最大值，则对于一个区间 $[l,r]$ 来说，由于其有有序性，故 $mn=mn+a_l \times x$，$mx=mx+a_r \times x$。  
**tips**：[警示后人](https://www.luogu.com.cn/discuss/698319)。
## 代码：  
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ls(x) ((x)<<1)
#define rs(x) ((x)<<1|1)
const int N=1e5+5;
struct todo{
	char op;int x;
}td[N];
struct node{
	int x,i,ans;
}a[N];
bool cmp1(const node &x,const node &y){
	return x.x<y.x;
}
bool cmp2(const node &x,const node &y){
	return x.i<y.i;
}
int q,n,L,R;
struct tree{
	int mn,mx,atag,mtag,btag,ftag;
}t[N*4];
void push_up(int i){
	t[i].mn=min(t[ls(i)].mn,t[rs(i)].mn);
	t[i].mx=max(t[ls(i)].mx,t[rs(i)].mx);
}
void amodify(int i,int k){
	t[i].mn+=k;
	t[i].mx+=k;
	t[i].atag+=k;
}
void mmodify(int i,int k){
	t[i].mn*=k;
	t[i].mx*=k;
	t[i].atag*=k;
	t[i].mtag*=k;
}
void fmodify(int i,int k){
	t[i].mn=t[i].mx=k;
	t[i].ftag=k;
	t[i].atag=t[i].btag=0;t[i].mtag=1;
}
void bmodify(int i,int l,int r,int k){
	t[i].mn+=a[l].x*k;
	t[i].mx+=a[r].x*k;
	t[i].btag+=k;
}
void push_down(int i,int l,int r){
	int mid=(l+r)>>1;
	if(t[i].ftag){
		fmodify(ls(i),t[i].ftag);
		fmodify(rs(i),t[i].ftag);
		t[i].ftag=0;
	}
	if(t[i].mtag!=1){
		mmodify(ls(i),t[i].mtag);
		mmodify(rs(i),t[i].mtag);
		t[i].mtag=1;
	}
	if(t[i].atag){
		amodify(ls(i),t[i].atag);
		amodify(rs(i),t[i].atag);
		t[i].atag=0;
	}
	if(t[i].btag){
		bmodify(ls(i),l,mid,t[i].btag);
		bmodify(rs(i),mid+1,r,t[i].btag);
		t[i].btag=0;
	}
}
void build(int i,int l,int r){
	if(l==r){
		t[i]={a[l].x,a[l].x,0,1,0,0};
		return;
	}
	int mid=(l+r)>>1;
	build(ls(i),l,mid);
	build(rs(i),mid+1,r);
	push_up(i);
	t[i].atag=t[i].ftag=t[i].btag=0;
	t[i].mtag=1;
}
void lupdate(int l,int r,int i){
	if(t[i].mx<L){
		fmodify(i,L);
		return;
	}
	push_down(i,l,r);
	int mid=(l+r)>>1;
	if(t[ls(i)].mn<L) lupdate(l,mid,ls(i));
	if(t[rs(i)].mn<L) lupdate(mid+1,r,rs(i));
	push_up(i);
}
void rupdate(int l,int r,int i){
	if(t[i].mn>R){
		fmodify(i,R);
		return;
	}
	push_down(i,l,r);
	int mid=(l+r)>>1;
	if(t[ls(i)].mx>R) rupdate(l,mid,ls(i));
	if(t[rs(i)].mx>R) rupdate(mid+1,r,rs(i));
	push_up(i);
}
int query(int nx,int l,int r,int i){
	if(l==r) return t[i].mn;
	push_down(i,l,r);
	int mid=(l+r)>>1;
	if(nx<=mid) return query(nx,l,mid,ls(i));
	else return query(nx,mid+1,r,rs(i));
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>q>>L>>R;
	for(int i=1;i<=q;i++)
		cin>>td[i].op>>td[i].x;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i].x;a[i].i=i;
	}
	sort(a+1,a+n+1,cmp1);
	build(1,1,n);
	for(int i=1,x;i<=q;i++){
		x=td[i].x;
		switch(td[i].op){
			case '+':amodify(1,x);
				break;
			case '-':amodify(1,-x);
				break;
			case '*':mmodify(1,x);
				break;
			case '@':bmodify(1,1,1,x);
				break;
		}
		lupdate(1,n,1);
		rupdate(1,n,1);
	}
	for(int i=1;i<=n;i++)
		a[i].ans=query(i,1,n,1);
	sort(a+1,a+n+1,cmp2);
	for(int i=1;i<=n;i++)
		cout<<a[i].ans<<'\n';
	return 0;
}
```
