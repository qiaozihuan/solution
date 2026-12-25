众所周知，2007 年珂朵莉还没有出生，所以我们可以用珂朵莉树。

每个操作，暴力去做颜色段就好了，先看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define iter set<node>::iterator
int n,m;
struct node{
	long long l,r;
	mutable long long val;
	node(long long _l,long long _r,long long _val){
//		if(_l>_r) swap(_l,_r);
		this->l=_l;
		this->r=_r;
		this->val=_val;
	}
};
bool operator < (node x,node y){
	return x.l<y.l;
}
set<node>odt;
iter split(int pos){
	if(pos>n) return odt.end();
	iter it=odt.lower_bound(node(pos,0,0));
	if(it!=odt.end() && it->l==pos) return it;
	it--;
	long long l=it->l,r=it->r,val=it->val;
	odt.erase(it);
	odt.insert(node(l,pos-1,val));
	return odt.insert(node(pos,r,val)).first;
}
inline void rorate(int k){
	iter e=split(n-k+1);
	set<node>s;
	for(iter it=odt.begin();it!=e;it++) s.insert(node(it->l+k,it->r+k,it->val));
	for(iter it=e;it!=odt.end();it++) s.insert(node((it->l+k-1)%n+1,(it->r+k-1)%n+1,it->val));//推的
	odt=s;
}
inline void flip(){
	iter b=split(2);
	set<node>s;
	s.insert(*odt.begin());
	int l=n;
	for(iter it=b;it!=odt.end();it++) s.insert(node(l-it->r+it->l,l,it->val)),l-=(it->r-it->l+1);
	odt=s;
}
inline void Swap(int x,int y){
	iter b1=split(x+1),b2=split(x),e1=split(y+1),e2=split(y);
	swap(b2->val,e2->val);
}
inline void Paint(int l,int r,int k){
	if(l<=r){
		iter e=split(r+1),b=split(l);
		odt.erase(b,e);
		odt.insert(node(l,r,k));
	}
	else{
		if(l==r+1){
			odt.clear();
			odt.insert(node(1,n,k));
		}
		else{
			iter b=split(l),e=split(r+1);
			odt.erase(b,odt.end());
			odt.insert(node(l,n,k));
			odt.erase(odt.begin(),e);
			odt.insert(node(1,r,k));
		}
	}
}
inline int Count(int l=1,int r=n){
	if(l<=r){
		iter e=split(r+1),b=split(l);
		int cnt=0,L=0,t=(odt.begin()->val==prev(odt.end())->val);
		for(iter it=b;it!=e;it++) if(it->val!=L) L=it->val,cnt++;
		if(cnt==1 || r!=n || l!=1) t=0;
		return cnt-t;
	}
	else{
		iter b=split(l),e=split(r+1);
		int cnt=0,L=0,t=(odt.begin()->val==prev(odt.end())->val);
		for(iter it=b;it!=odt.end();it++) if(it->val!=L) L=it->val,cnt++;
		L=0;
		for(iter it=odt.begin();it!=e;it++) if(it->val!=L) L=it->val,cnt++;
		cnt-=t;
		return cnt;
	}
}
int main() {
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		odt.insert(node(i,i,x));
	}
//	odt.insert(node(n+1,n+1,0));
	int q;
	cin>>q;
	while(q--){
		string opt;
		cin>>opt;
		if(opt=="R"){
			int k;
			cin>>k;
			rorate(k);
		}
		if(opt=="F") flip();
		if(opt=="S"){
			int x,y;
			cin>>x>>y;
			Swap(x,y);
		}
		if(opt=="P"){
			int l,r,k;
			cin>>l>>r>>k;
			Paint(l,r,k);
		}
		if(opt=="C") cout<<Count()<<"\n";
		if(opt=="CS"){
			int l,r;
			cin>>l>>r;
			cout<<Count(l,r)<<"\n";
		}
//		for(iter it=odt.begin();it!=odt.end();it++) 
//cout<<it->l<<" "<<it->r<<" "<<it->val<<"\n";
//		for(int i=it->l;i<=it->r;i++) cout<<it->val<<" ";
//		cout<<"\n";
	}
	return 0;
}
```
没啥好讲的。

然后 90 pts。

又发现前两个操作耗时高。

一看 ODT 的题解。

哇，前两个操作可以直接维护偏移量与是否反转。

所以，直接维护两个信息。

每次计算一个坐标所对应在 ODT 上的坐标,就可以 AC。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define iter set<node>::iterator
int n,m,mov;
struct node{
	long long l,r;
	mutable long long val;
	inline node(long long _l,long long _r,long long _val){
//		if(_l>_r) swap(_l,_r);
		this->l=_l;
		this->r=_r;
		this->val=_val;
	}
};
inline bool operator < (node x,node y){
	return x.l<y.l;
}
set<node>odt;
inline iter split(int pos){
	if(pos>n) return odt.end();
	iter it=odt.lower_bound(node(pos,0,0));
	if(it!=odt.end() && it->l==pos) return it;
	it--;
	long long l=it->l,r=it->r,val=it->val;
	odt.erase(it);
	odt.insert(node(l,pos-1,val));
	return odt.insert(node(pos,r,val)).first;
}
inline void rorate(int k){
	iter e=split(n-k+1);
	set<node>s;
	for(iter it=odt.begin();it!=e;it++) s.insert(node(it->l+k,it->r+k,it->val));
	for(iter it=e;it!=odt.end();it++) s.insert(node((it->l+k-1)%n+1,(it->r+k-1)%n+1,it->val));
	odt=s;
}
inline void flip(){
	iter b=split(2);
	set<node>s;
	s.insert(*odt.begin());
	int l=n;
	for(iter it=b;it!=odt.end();it++) s.insert(node(l-it->r+it->l,l,it->val)),l-=(it->r-it->l+1);
	odt=s;
}
inline int get(int x){
	int t=split(x)->val;
	return t;
}
inline void Paint(int l,int r,int k){
	if(l<=r){
		iter e=split(r+1),b=split(l);
		odt.erase(b,e);
		odt.insert(node(l,r,k));
	}
	else{
		if(l==r+1){
			odt.clear();
			odt.insert(node(1,n,k));
		}
		else{
			iter b=split(l),e=split(r+1);
			odt.erase(b,odt.end());
			odt.insert(node(l,n,k));
			odt.erase(odt.begin(),e);
			odt.insert(node(1,r,k));
		}
	}
}
inline int Count(int l=1,int r=n){
	vector<node>v;
	if(l<=r){
		iter e=split(r+1),b=split(l);
		int cnt=0,L=0,Left=0,t=(odt.begin()->val==prev(odt.end())->val);
		for(iter it=b;it!=e;it++) if(it->val!=L) v.push_back(node(Left,it->l-1,L)),L=it->val,Left=it->l,cnt++;
		for(int i=1;i<v.size();i++) Paint(v[i].l,v[i].r,v[i].val);
		if(cnt==1 || r!=n || l!=1) t=0;
		return cnt-t;
	}
	else{
		iter b=split(l),e=split(r+1);
		int cnt=0,L=0,t=(odt.begin()->val==prev(odt.end())->val);
		for(iter it=b;it!=odt.end();it++) if(it->val!=L) L=it->val,cnt++;
		L=0;
		for(iter it=odt.begin();it!=e;it++) if(it->val!=L) L=it->val,cnt++;
		cnt-=t;
		return cnt;
	}
}
int rev=1;
inline int RL(int x){
	if(rev==-1) x=n-x+2;//反转 
	x-=mov;//移动 
	if(x>n) x-=n;//回正 
	if(x<=0) x+=n;
	return x;
}
int main() {
	ios::sync_with_stdio(0);
//	freopen("necklace10.in","r",stdin);
//	freopen("O.out","w",stdout);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		odt.insert(node(i,i,x));
	}
//	odt.insert(node(n+1,n+1,0));
	int q;
	cin>>q;
	while(q--){
		string opt;
		cin>>opt;
		if(opt=="R"){
			int k;
			cin>>k;
			mov+=k*rev;//维护偏移量 
			if(mov>n) mov-=n;
			if(mov<=0) mov+=n;//让 mov 好一点 
//			rorate(k);
		}
		if(opt=="F") rev*=-1;
		if(opt=="S"){
			int x,y;
			cin>>x>>y;
			x=RL(x),y=RL(y);
			int p=get(x),q=get(y);
			Paint(x,x,q),Paint(y,y,p);
		}
		if(opt=="P"){
			int l,r,k;
			cin>>l>>r>>k;
			l=RL(l),r=RL(r);
			if(rev==-1) swap(l,r);
			Paint(l,r,k);
		}
		if(opt=="C") cout<<Count()<<"\n";
		if(opt=="CS"){
			int l,r;
			cin>>l>>r;
			l=RL(l),r=RL(r);
			if(rev==-1) swap(l,r);
			cout<<Count(l,r)<<"\n";
		}
//		for(iter it=odt.begin();it!=odt.end();it++) 
//cout<<it->l<<" "<<it->r<<" "<<it->val<<"\n";
//		for(int i=it->l;i<=it->r;i++) cout<<it->val<<" ";
//		cout<<"\n";
	}
	return 0;
}
```
