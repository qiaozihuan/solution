模拟赛荣幸场切。

和 @[xz001](https://www.luogu.com.cn/user/674967) 交流时发现题解区还没有这种做法，于是来写题解了。


时间复杂度 $\Theta(nk \log n)$。

---

考虑 $k=1$ 怎么做。$k=10$ 只需要把 $k=1$ 跑 $10$ 遍就行了。

询问的点一定在一条链上，有没有启发？比如说能不能把距离 $=r$ 这个条件刻画的好看一点？

![](https://cdn.luogu.com.cn/upload/image_hosting/5j9mxtf0.webp)

图中把一条链上的点都弄上了编号，并分左右两边用很简单的方法刻画了距离 $=r$ 这个条件。

只要开一个类似于桶的东西，把左边 $-x+d$ 位置的点权和右边 $z+d$ 位置的点权扔进动态开点线段树里，直接线段树上二分就行了。

从左往右扫描线即可。

```cpp
#include <bits/stdc++.h>
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
/*
When we've done it all, Besides,
we've ever given all each other heart and faith
All the morning we will see
As ever, be my love, you'll ever be the one forevermore
oh,and this code is by qqqaaazzz.

链拉出来做 
*/
int n,k,q;
vector<int>v[100010];
int p[100010];
int EE[100010];
int a[100010];
vector<array<int,3> > Qs[100010];
int final[100010];
pair<int,int>SINGLE;
int FA[100010];

void dfs(int d,int fa){
	FA[d]=fa;
	for(auto i : v[d]){
		if(i!=fa)dfs(i,d);
	}
}
vector<pair<int,int> > oil[100010];
bool ever[100010];//永久的 
int A[100010];
int tuu[100010];
int col[100010];//临时的 

struct Node{
	int l,r;
	int ls,rs;
	int sum;
};
Node t[10000010];//空间 2nlogn 
int idx;
int getnode(int l,int r){
	++idx;
	t[idx].l=l;
	t[idx].r=r;
	t[idx].ls=t[idx].rs=t[idx].sum=0;
	return idx;
}
void pushup(int d){
	t[d].sum=t[t[d].ls].sum+t[t[d].rs].sum;
}
int h1[300010],h2[300010];
void add(int d,int pos,int val){
	if(t[d].l==t[d].r){
		t[d].sum+=val;
		return;
	}
	int mid=(t[d].l+t[d].r)/2;
	if(pos<=mid){
		if(t[d].ls==0)t[d].ls=getnode(t[d].l,mid);
		add(t[d].ls,pos,val);
	}
	else{
		if(t[d].rs==0)t[d].rs=getnode(mid+1,t[d].r);
		add(t[d].rs,pos,val);
	}
	pushup(d);
}
void find(int dpt,int rt,int d,int fa){
	oil[rt].push_back({dpt,p[d]});
	for(auto i : v[d]){
		if(i!=fa&&col[i]==0){
			find(dpt+1,rt,i,d);
		}
	}
}
void revange(int id,int _,int __,int k){
	//断言，id 的答案就是 h1[_] 拼上 h2[__] 的第 k 小数
	int l=1,r=n,res=0;
	_=h1[_];
	__=h2[__];
	
	while(l<r){
		int mid=(l+r)/2;
		if(t[t[_].ls].sum+t[t[__].ls].sum>=k){
			_=t[_].ls;
			__=t[__].ls;
			r=mid;
		}
		else{
			k-=(t[t[_].ls].sum+t[t[__].ls].sum);
			_=t[_].rs;
			__=t[__].rs;
			l=mid+1;
		}
	}
	final[id]=l;
}
void player(int id){
	idx=0;//重启
	
	int cnt=0;
	while(id){
		A[++cnt]=id;
		id=FA[id];
	}
	for(int i=1;i<=n;i++)col[i]=0;
	for(int i=1;i<=cnt;i++)col[A[i]]=1,oil[A[i]].clear();
	for(int i=1;i<=cnt;i++){
		find(0,A[i],A[i],0);
	}
	for(int i=1;i<=2*n;i++){
		h1[i]=getnode(1,n);//空的树
		h2[i]=getnode(1,n);
	}
	//加入右边计划，然后调整成左边计划
	for(int i=1;i<=cnt;i++){
		for(auto j : oil[A[i]]){
			add(h2[i+j.first],j.second,1);
		}
	}
	for(int i=1;i<=cnt;i++){
		for(auto j : oil[A[i]]){
			add(h2[i+j.first],j.second,-1);
			add(h1[j.first-i+n],j.second,1);
		}
		if(ever[A[i]]==0){
			ever[A[i]]=1;
			++SINGLE.second;
			for(auto k : Qs[A[i]]){
				revange(k[2],k[0]-i+n,k[0]+i,k[1]);
			}
		}
	}
}

signed main()
{
	cin>>n>>k>>q;++n;
	for(int i=1;i<=n;i++)cin>>p[i],EE[i]=p[i];
	sort(EE+1,EE+n+1);
	for(int i=1;i<=n;i++)p[i]=lower_bound(EE+1,EE+n+1,p[i])-EE;
	for(int i=1;i<=n;i++){
		tuu[p[i]]=i;
	}
	
	for(int i=1;i<=k;i++)cin>>a[i],++a[i];
	for(int i=1;i<=n-1;i++){
		int x,y;
		cin>>x>>y;++x,++y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	dfs(n,0);
	
	for(int i=1;i<=q;i++){
		int op;
		cin>>op;
		if(op==1)SINGLE.first=i;
		else{
			int x,r,k;
			cin>>x>>r>>k;++x;
			Qs[x].push_back({r,k,i});
		}
	}
	for(int i=1;i<=k;i++){
		player(a[i]);
	}
	for(int i=1;i<=q;i++){
		if(i==SINGLE.first)cout<<SINGLE.second<<"\n";
		else{
			cout<<tuu[final[i]]-1<<"\n";//最后 final 放的是值。 
		}
	}
	return 0;
}
```
