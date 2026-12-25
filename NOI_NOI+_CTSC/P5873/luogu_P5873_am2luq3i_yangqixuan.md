## 题目分析

这道题前面的点会影响后面的矩形，而前面的矩形也会影响后面的点，是前面的操作影响后面操作类型的题目，显然需要使用 cdq 分治来进行，那么问题变成了要如何统计有多少个前面操作会影响后面的操作。

我们先讨论前面为矩形，后面为点的情况。想象一下，一个点在什么时候会在矩形里，显然是 $x$ 坐标和 $y$ 坐标都在矩形的左下和右上的 $x$ 和 $y$ 的坐标内。$x$ 坐标很好维护，可以用树状数组或线段树，那 $y$ 坐标咋维护呢？如果一个矩形，它的上边已经离开了，那肯定不会加入统计，所以我们只需使用扫描线维护即可。

现在，我们来讨论一下前面为点，后面为矩形的情况。就像前面所说，一个点在矩形内，只会是 $y$ 和 $x$ 坐标在矩形的左下和右上之间，那我们可以通过差分，求 $y$ 坐标小于等于比 $y_2$ 的点的个数减去 $y$ 坐标比 $y_1$ 小的个数（当然，$x_2\ge x\ge x_1$）。

这样，你就能 AC 这道题了！

## CODE

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int Q=1e5+10;
int val[Q*2],valsz,tot=0;
unordered_map<int,int>ma,ma2;
ll ans[Q];
struct query {
	int type,x1,y1,x2,y2,tme;
}que[Q];
struct line {
	int y,l,r,v,t;
};
struct Bit {//维护矩形
	ll t[Q*2];
	void add(int p,int v) {
		for(int i=p;i<=valsz;i+=i&-i)t[i]+=v;
	}
	void insert(int l,int r,int v) {//差分树状数组
		add(l,v);
		if(r+1<=valsz)
		add(r+1,-v);
	}
	ll query(int p) {
		ll many=0;
		for(int i=p;i>0;i-=i&-i)many+=t[i];
		return many;
	}
}B;
struct Bit2 {//维护点
	ll t[Q*2];
	void insert(int p,int v) {
		for(int i=p;i<=valsz;i+=i&-i)t[i]+=v;
	}
	ll query(int l,int r) {
		ll back=0;
		for(int i=r;i>0;i-=i&-i)back+=t[i];
		if(l-1>0)
		for(int i=l-1;i>0;i-=i&-i)back-=t[i];
		return back;
	}
}B2;
auto cmpa=[](query a,query b)->bool {
	if(a.type!=b.type)return a.type>b.type;
	if(a.type==1)return a.y1<b.y1;
	if(a.type==2)return a.y1<b.y1;
};
auto cmpb=[](query a,query b)->bool {
	if(a.type!=b.type)return a.type<b.type;
	if(a.type==1)return a.y1<b.y1;
	if(a.type==2)return a.y1!=b.y1?a.y1<b.y1:a.y2<b.y2;
};
auto cmpc=[](line a,line b)->bool {
	return a.y!=b.y?a.y<b.y:a.v>b.v;
};
void cdq(int l,int r) {
	if(l==r)return;
	int mid=(l+r)/2;
	cdq(l,mid);
	cdq(mid+1,r);
	sort(que+l,que+mid+1,cmpa);
	sort(que+mid+1,que+r+1,cmpb);
	vector<line>L;
	int End=l-1,End2=mid;
	for(int i=l;i<=mid&&que[i].type==2;i++) {
		End=i;
		L.push_back(line{que[i].y1,ma[que[i].x1],ma[que[i].x2],1,0});//将矩形边加入vector
L.push_back(line{que[i].y2+1,ma[que[i].x1],ma[que[i].x2],-1,0});
	}
	sort(L.begin(),L.end(),cmpc);
	int now=0;
	for(int i=mid+1;i<=r&&que[i].type==1;i++) {
		End2=i;
		while(now<L.size()&&L[now].y<=que[i].y1)B.insert(L[now].l,L[now].r,L[now].v),now++;
		ans[que[i].tme]+=B.query(ma[que[i].x1]);
	}
	for(int i=0;i<now;i++)B.insert(L[i].l,L[i].r,-L[i].v);
	L.clear();
	for(int i=End2+1;i<=r;i++) {
		L.push_back(line{que[i].y1-1,ma[que[i].x1],ma[que[i].x2],-1,que[i].tme});
		L.push_back(line{que[i].y2,ma[que[i].x1],ma[que[i].x2],1,que[i].tme});
	}
	sort(L.begin(),L.end(),cmpc);
	now=End+1;
	for(int i=0;i<L.size();i++) {
		while(now<=mid&&que[now].y1<=L[i].y)B2.insert(ma[que[now].x1],1),now++;
		ans[L[i].t]+=L[i].v*B2.query(L[i].l,L[i].r);
	}
	for(int i=End+1;i<now;i++)B2.insert(ma[que[i].x1],-1);
	return;
}
int main() {
	int q;
	cin>>q;
	for(int i=1;i<=q;i++) {
		cin>>que[i].type;
if(que[i].type==1)cin>>que[i].x1>>que[i].y1,val[++tot]=que[i].x1;
		else cin>>que[i].x1>>que[i].y1>>que[i].x2>>que[i].y2,val[++tot]=que[i].x1,val[++tot]=que[i].x2;
		que[i].tme=i;
	}
	sort(val+1,val+tot+1);
	valsz=unique(val+1,val+tot+1)-val-1;
	for(int i=1;i<=valsz;i++)ma[val[i]]=i;
	cdq(1,q);
	for(int i=1;i<=q;i++)ans[i]+=ans[i-1];
	for(int i=1;i<=q;i++)cout<<ans[i]<<endl;
} 
```
