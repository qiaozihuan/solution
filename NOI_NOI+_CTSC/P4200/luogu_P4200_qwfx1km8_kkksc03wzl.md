## 前言 ##
下面的题解介绍了如何通过 STL+O2 优化水过本题，如果您想学习正经算法，请划走。。


# 进入正题 #

## STEP0 题意重现 ##
本题要求维护出每一只鸟从第 $0$ 到 $t$ 时刻所经过的坐标的中，**其他鸟** 的数量的最大值以及 **其他鸟** 中威武值的最大值。

## STEP1 基本想法 ##
题目中的坐标范围很大，可以很自然地想到把坐标离散化。我们把输入中出现的坐标离线下来，以 $x$ 坐标为第一关键字，$y$ 坐标为第二关键字，排序后给每个坐标一个编号。

因为每个坐标可能有多只鸟，还要支持实时插入和删除，我们能想到对于每一个坐标维护一个以 bird 为类型的 set。同时，用 set 维护还有一个好处，我们可以很方便地取出每一只鸟除自己外的最大威武值。

于是我们有了一个初步的思路：首先，把坐标离散化；然后把每一只鸟的初始信息（包括坐标编号，威武值）打个包扔进 set 里；接着对于每一个坐标上，把其所有鸟的答案初始化；最后进行 $q$ 次命令，对于第 $i$ 次命令，更新一下对应鸟的坐标编号，把它插入 set 里，更新它所在坐标里的鸟的答案。


## STEP2 注意&卡常小优化 ##
	
 1、bird 类型里的重载运算符要注意不仅仅对 $w$ 排序，同时也要对它作为一只鸟的编号进行排序，这样才能保证使用 set 时能够唯一确定每一只鸟。
 
 2、在进行 $q$ 次命令时，如果直接每一次暴力更新，吸氧气也会 TLE。其实如果数据保证随机，就已经过了。但是出题人有意要卡死我们。所以我们考虑在什么情况下会被卡炸。显然，如果把一直往同一个坐标位置放鸟，我们又暴力更新，最坏就退化成 $O(qn)$ 了。所以我们给他加一个特判，在某些情况下其实不更新，等到必须更新时一起更新就可以。（类似于线段树懒标记的思想）显然，如果下一次没有把鸟往当前位置上移动，或者说下一次要移动当前位置的鸟，又或者当前是最后一次命令，我们就不得不更新了。因为以上几种情况都有可能因为没及时更新答案而导致答案变更劣。
 
 ## STEP3 CODE ##
 ```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<set>
using namespace std;
struct node{
	int x,y;
	bool operator<(const node t)const{return x==t.x?y<t.y:x<t.x;}
	bool operator==(const node t)const{return x==t.x&&y==t.y;}// 后面使用了unique，但是好像不用去重也行 
}nod[330005];
struct bird{
	int id,w,bid;// id为鸟离散化后的坐标编号，w为威武值，bid为它作为一只鸟的编号 
	node t;// 鸟的坐标 
	bool operator<(const bird t)const{return w!=t.w?w<t.w:bid<t.bid;}// 两个维度，唯一确定一只鸟 
}a[30005];
struct A{int mx_tj=0,mx_sq=0;}ans[30005];// 答案 
struct query{
	int u;// 命令的鸟的编号 
	node t;// 命令到达的坐标 
}ask[300005];
int tot;
set<bird>st[330005];
void update(int i){//更新编号为 i 的坐标 
	if(st[i].size()<=1){return;} // 如果坐标上鸟的个数小于两个，无需更新 
	set<bird>::iterator it=st[i].begin(),it2=st[i].end();
	it2--;int tmp=st[i].size()-1;
	for(; it!=st[i].end(); it++){
		ans[it->bid].mx_tj=max(ans[it->bid].mx_tj,tmp);
		if(it!=it2)ans[it->bid].mx_sq=max(it2->w,ans[it->bid].mx_sq);// 如果最大值不是自己，那就直接用最大值更新 
		else it2--,ans[it->bid].mx_sq=max(it2->w,ans[it->bid].mx_sq);// 否则用不严格次大值更新
	}
}
int main(){
	// 离散化 & 输入 
	int n,q;
	scanf("%d",&n);
	for(int i=1; i<=n; i++){
		scanf("%d%d%d",&a[i].w,&a[i].t.x,&a[i].t.y);
		a[i].bid=i;
		nod[++tot]=a[i].t;
	}
	scanf("%d",&q);
	for(int i=1; i<=q; i++){
		scanf("%d%d%d",&ask[i].u,&ask[i].t.x,&ask[i].t.y);
		nod[++tot]=ask[i].t;
	}
	sort(nod+1,nod+1+tot);
	tot=unique(nod+1,nod+1+tot)-nod-1;
	
	
	//初始化 
	for(int i=1; i<=n; i++){
		a[i].id=lower_bound(nod+1,nod+1+tot,a[i].t)-nod;
		st[a[i].id].insert(a[i]);
	}
	for(int i=1; i<=tot; i++)update(i);
	
	//模拟每一次命令 
	for(int i=1; i<=q; i++){
		int id=lower_bound(nod+1,nod+1+tot,ask[i].t)-nod;
		if(id==a[ask[i].u].id){continue;}
		st[a[ask[i].u].id].erase(a[ask[i].u]);
		
		//更新鸟 
		a[ask[i].u].id=id;
		a[ask[i].u].t=ask[i].t;
		
		
		st[id].insert(a[ask[i].u]);
		
		//卡常小优化 
		if(i==q)update(id);
		else{
			int idd=lower_bound(nod+1,nod+1+tot,ask[i+1].t)-nod;
			if(id!=idd||a[ask[i+1].u].id==id)update(id);
		}
		
	}for(int i=1; i<=n; i++)printf("%lld\n",ans[i].mx_sq*1ll*ans[i].mx_tj);
	return 0;
} 
```
