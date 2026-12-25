# 做法
考虑 KD-tree。  
首先考虑什么情况下一个区间可以和 ${(l,r)}$ 有交：  
![](https://cdn.luogu.com.cn/upload/image_hosting/cjkzo1zc.png)  
首先我们将每一个区间抽象到一个二维坐标系上的每一个点，然后找到左下到右上的一条对角线，那么显然这个对角线的上面是有点的，下面是没有点的，找到 $(l,r)$，考虑什么时候他们没有交。当且仅当 $l'>r$ 或 $r'<l$，那么抽象到图上就是横坐标超过了他的纵坐标或者纵坐标小于横坐标，通过找到 $(l,l),(r,r)$，就可以找到有交的区间了，进一步的可以发现做 $(l,r)$ 关于 $y=x$ 的对称点 $(r,l)$，这个节点的左上方的所有点和他都是有交的，那么就可以在二维平面上快速找到所有有交的节点了。  
现在思考题目要求的是什么，那么就是一些询问会 +1，另外一些会直接清零，然后问每一个节点的历史最大值是多少，那么考虑怎么让这些二维平面上的节点在矩阵修改的时候尽可能连续，发现 K-D tree 正好满足这些特性，那么剩下就很容易了，学过吉司机及其变体的基本上都知道如何维护历史最大值（本人喜欢将历史最大值归为吉司机线段树的变体），那么直接使用类似的方式维护历史最大值即可。
# 代码
```cpp
#include<algorithm>
#include<iostream>
#include<climits>
#include<cstring>
#include<cmath>
#define ll long long
#define endl '\n'
#define P pair<int,int>
#define fi first
#define se second

using namespace std;
const int N=4e5+9,Inf=1e9;
int root[N],n,q;
P a[N];

inline void getmx(int &x,int y){x=max(x,y);}
inline void getmn(int &x,int y){x=min(x,y);}
struct Tag{
	int mx,now;
	int tag1,Tag1;
	int tag2,Tag2;
	int t;
	//tag1:add
	//tag2:change into
}tag[N];
struct node{
	int lson,rson;
	int p[2],mn[2],mx[2];
}tr[N];
struct KDT{
	int cnt,temp[N],idx;
	Tag base1={0,0,1,1,0,0,0};
	Tag base2={0,0,0,0,0,0,1};
	
	inline int allin(int x,int y,int xx,int yy,int id){
		if(tr[id].mn[0]>=x && tr[id].mx[0]<=xx &&
		tr[id].mn[1]>=y && tr[id].mx[1]<=yy) return 1;
		return 0;
	}
	inline int allout(int x,int y,int xx,int yy,int id){
		if(tr[id].mn[0]>xx || tr[id].mx[0]<x) return 1;
		if(tr[id].mn[1]>yy || tr[id].mx[1]<y) return 1;
		return 0;
	}
	inline int nodein(int x,int y,int xx,int yy,int id){
		if(x<=tr[id].p[0] && tr[id].p[0]<=xx &&
		y<=tr[id].p[1] && tr[id].p[1]<=yy)
			return 1;
		return 0;
	}
	
	inline void newnode(int x,int y){
		idx++;
		temp[++cnt]=idx;
		tr[idx].p[0]=x;tr[idx].p[1]=y;
		for(int i=0;i<2;i++){
			tr[idx].mx[i]=tr[idx].p[i];
			tr[idx].mn[i]=tr[idx].p[i];
		}
		return void();
	}
	
	inline void spread(int id,Tag tg){
		//T:final
		if(tg.Tag1 || tg.tag1){
			getmx(tag[id].mx,tag[id].now+tg.tag1);
			tag[id].now+=tg.Tag1;
			
			if(tag[id].t){
				getmx(tag[id].tag2,tag[id].Tag2+tg.tag1);
				tag[id].Tag2+=tg.Tag1;
			}else{
				getmx(tag[id].tag1,tag[id].Tag1+tg.tag1);
				tag[id].Tag1+=tg.Tag1;
			}
		}
		if(tg.t){
			getmx(tag[id].mx,tg.tag2);
			tag[id].now=tg.Tag2;
			tag[id].t=1;
			
			getmx(tag[id].tag2,tg.tag2);
			tag[id].Tag2=tg.Tag2;
		}
	}
	inline void pushup(int id){
		int ls=tr[id].lson,rs=tr[id].rson;
		for(int i=0;i<2;i++){
			tr[id].mx[i]=tr[id].p[i];
			tr[id].mn[i]=tr[id].p[i];
			if(ls) getmx(tr[id].mx[i],tr[ls].mx[i]);
			if(rs) getmx(tr[id].mx[i],tr[rs].mx[i]);
			if(ls) getmn(tr[id].mn[i],tr[ls].mn[i]);
			if(rs) getmn(tr[id].mn[i],tr[rs].mn[i]);
		}
	}
	inline void pushdown(int id){
		spread(tr[id].lson,tag[id]);
		spread(tr[id].rson,tag[id]);
		tag[id].tag1=tag[id].Tag1=0;
		tag[id].tag2=tag[id].Tag2=0;
		tag[id].t=0;
	}
	
	inline void clear(int id){
		temp[++cnt]=id;
		pushdown(id);
		if(tr[id].lson) clear(tr[id].lson);
		if(tr[id].rson) clear(tr[id].rson);
	}
	inline int build(int l,int r,int opt){
		int mid=l+r>>1;
		nth_element(temp+l,temp+mid,temp+r+1,
		[opt](int a,int b){return tr[a].p[opt]<tr[b].p[opt];});
		
		int now=temp[mid];
		if(l<mid){
			tr[now].lson=build(l,mid-1,opt^1);
		}else tr[now].lson=0;
		if(r>mid){
			tr[now].rson=build(mid+1,r,opt^1);
		}else tr[now].rson=0;
		
		pushup(now);
		return now;
	}
	inline void change(int id,int x,int y,int xx,int yy){
//		cout<<id<<' '<<x<<' '<<y<<' '<<xx<<' '<<yy<<' '<<tr[id].p[0]<<' '<<tr[id].p[1]<<endl;
//		cout<<tr[id].mn[0]<<' '<<tr[id].mn[1]<<' '<<tr[id].mx[0]<<' '<<tr[id].mx[1]<<endl;
		if(!id) return void();
		
		if(allin(x,y,xx,yy,id)){
			spread(id,base1);
			return void();
		}
		if(allout(x,y,xx,yy,id)){
			spread(id,base2);
			return void();
		}
		
		pushdown(id);
		
		if(nodein(x,y,xx,yy,id)){
			tag[id].now++;
			getmx(tag[id].mx,tag[id].now);
		}else{
			tag[id].now=0;
		}
		
		change(tr[id].lson,x,y,xx,yy);
		change(tr[id].rson,x,y,xx,yy);
		
		pushup(id);
		return void();
	}
	
}kdt;

int main(){
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>a[i].fi>>a[i].se;
	for(int i=1;i<=q;i++){
		int x,y;
		cin>>x>>y;
		kdt.newnode(x,y);
	}
	root[1]=kdt.build(1,kdt.cnt,0);
	for(int i=1;i<=n;i++)
		kdt.change(root[1],1,a[i].fi,a[i].se,Inf);
	kdt.clear(root[1]);
	for(int i=1;i<=q;i++)
		cout<<tag[i].mx<<endl;
	
	return 0;
}

```
