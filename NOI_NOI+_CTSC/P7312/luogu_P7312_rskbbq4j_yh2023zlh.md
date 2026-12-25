数据结构，爽！

---

提供一种不用 cdq 的方法。

首先第一步，肯定是从后往前加入矩形，判断当前矩形是否与后面的矩形有交。

先把横坐标放成线段树区间，在遍历节点时考虑纵坐标区间。查询当前节点时，若这个区间 $[L,R]$ 与先前的区间无交，则先前所有 $l≤R$ 的区间都应满足 $r≤L$，并且这个是充分的。

所有考虑对线段树每个节点用树状数组维护前缀最大值。每次在 $L$ 的地方插入 $R$。

码量很小。

```cpp
#include<bits/stdc++.h>
#define lowbit(x) (x&-x)
using namespace std;
const int N=2e5+7;
int n,m,l[N],r[N],x[N],y[N],idx,cnt,ans[N];
map<int,int> mp;
struct BIT{
	vector<int> v,rk;
	BIT(){v.clear(),rk.clear(),rk.push_back(-1);}
	void insert(int x){rk.push_back(x);}
	void init(){
		sort(rk.begin(),rk.end());
		for(int i=0;i<rk.size();i++) v.push_back(-1);
	}
	int bin_sr(int x){
		int l=0,r=rk.size()-1,mid=0,ans=0;
		while(l<=r){
            mid=l+r>>1;
			if(rk[mid]<=x) ans=mid,l=mid+1;
			else r=mid-1;
		}
		return ans;
	}
	void add(int k,int x){
		k=bin_sr(k);
		while(k<v.size()) v[k]=max(v[k],x),k+=lowbit(k);
	}
	bool ask(int l,int r){
		r=bin_sr(r);
		int res=-1;
		while(r) res=max(res,v[r]),r-=lowbit(r);
		return res>=l;
	}
};
struct node{
	int l,r;
	BIT v,v_;
}t[N*2];
int init(int l,int r){
	int mid=l+r>>1,pos=++idx;
	if(l==r) return pos;
	t[pos].l=init(l,mid),t[pos].r=init(mid+1,r);
	return pos;
}
void add(int l,int r,int x,int y,int p,int pos){
	int mid=l+r>>1;
	t[pos].v.insert(p);
	if(l==x&&r==y){
		t[pos].v_.insert(p);
		return;
	}
	if(y<=mid) add(l,mid,x,y,p,t[pos].l);
	else if(x>mid) add(mid+1,r,x,y,p,t[pos].r);
	else add(l,mid,x,mid,p,t[pos].l),add(mid+1,r,mid+1,y,p,t[pos].r);
}
void func(int l,int r,int pos){
	int mid=l+r>>1;
	t[pos].v.init(),t[pos].v_.init();
	if(l==r) return;
	func(l,mid,t[pos].l),func(mid+1,r,t[pos].r);
}
void modi(int l,int r,int x,int y,int L,int R,int pos){
	int mid=l+r>>1;
	t[pos].v.add(L,R);
	if(l==x&&r==y){
		t[pos].v_.add(L,R);
		return;
	}
	if(y<=mid) modi(l,mid,x,y,L,R,t[pos].l);
	else if(x>mid) modi(mid+1,r,x,y,L,R,t[pos].r);
	else modi(l,mid,x,mid,L,R,t[pos].l),
	modi(mid+1,r,mid+1,y,L,R,t[pos].r);
}
bool ask(int l,int r,int x,int y,int L,int R,int pos){
	int mid=l+r>>1;
    if(l==x&&r==y) return t[pos].v.ask(L,R);
    bool res=t[pos].v_.ask(L,R);
	if(res) return 1;
	if(y<=mid) return ask(l,mid,x,y,L,R,t[pos].l);
	else if(x>mid) return ask(mid+1,r,x,y,L,R,t[pos].r);
	else return ask(l,mid,x,mid,L,R,t[pos].l)||
	ask(mid+1,r,mid+1,y,L,R,t[pos].r);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>l[i]>>x[i]>>r[i]>>y[i];
		r[i]+=l[i],y[i]+=x[i],r[i]--,y[i]--;
		mp[l[i]]=1,mp[r[i]]=1;
	}
	for(auto i:mp) mp[i.first]=++cnt;
	for(int i=1;i<=n;i++) l[i]=mp[l[i]],r[i]=mp[r[i]];
	init(1,cnt);
	for(int i=1;i<=n;i++) add(1,cnt,l[i],r[i],x[i],1);
	func(1,cnt,1);
	for(int i=n;i>=1;i--){
        ans[i]=ask(1,cnt,l[i],r[i],x[i],y[i],1);
		modi(1,cnt,l[i],r[i],x[i],y[i],1);
	}
    for(int i=1;i<=n;i++) cout<<(ans[i]?"NE\n":"DA\n");
	return 0;
}
```
