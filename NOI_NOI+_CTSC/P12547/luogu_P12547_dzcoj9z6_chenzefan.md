[题目传送门](https://www.luogu.com.cn/problem/P12547)
## 思路
三倍经验，[P8304](https://www.luogu.com.cn/problem/P8304)、[P4786](https://www.luogu.com.cn/problem/P4786)、[P12547](https://www.luogu.com.cn/problem/P12547)。

[P8304](https://www.luogu.com.cn/problem/P8304) 和 [P4786](https://www.luogu.com.cn/problem/P4786) 本质相同。区别是字符、特殊情况、输入、输出。

以前者为例，用常见的 trick 把 `0` 看成 $-1$，把 `1` 看成 $+1$。题目变成：在给定区间里删除尽量少的 $-1$，使得剩下部分的所有前缀和、后缀和都不小于 $0$。我们考虑计算最少删除数。

结论：最少删除数等于区间最大子段和减区间总和。
::::info[证明]
> 引理：一个序列满足“所有前缀和、后缀和均 $\ge0$”，当且仅当它的最大子段和等于它的总和。

设区间总和为 $S$，最大子段和为 $S'$。
:::info[证明]
**必要性：**

由于所有前缀和、后缀和均 $\ge0$，那么对于任意前缀或后缀，其和 $\le S$。

因此任意子段的和都 $\le S$。

最大子段可以选择整个序列。子段和取到上界 $S$。

**充分性：**

若 $S'=S$，则任意子段和都 $\le S$。

对任意前缀，其和 $S_1\le S$，所以对应的后缀和 $S-S_1\ge 0$。

对任意后缀，其和 $S_2\le S$，所以对应的前缀和 $S-S_2\ge 0$。

因此所有前缀和、后缀和都 $\ge0$。

引理得证。
:::
删除一个 $-1$ 会让剩余总和 $+1$。  

若删除 $k$ 个后满足前后缀和都 $\ge0$，由引理知此时最大子段和等于总和，即 $S+k$。

又因为删除 $-1$ 不会让任何子段和变小，所以剩余最大子段和至少为 $S'$，所以：
$$
S+k\ge S' \Rightarrow k\ge S'-S
$$
下界可以取到。所以最少删除次数为 $S'-S$。

结论得证。
::::
于是只需要计算最大子段和。考虑线段树。维护区间前缀最大、后缀最大、总和、子段最大。

观察到当前节点的前缀最大可以从**左区间的前缀最大**和**左区间的总和加上右区间的前缀最大**进行转移。

后缀同理。

子段可以从**左区间子段最大**、**右区间子段最大**和**左区间最大后缀加上右区间最大前缀**进行转移。

时间复杂度 $O(n+q\log n)$。

现在考虑带修改的 [P12547](https://www.luogu.com.cn/problem/P12547)。

发现修改是乘 $-1$ 操作。每次遍历到叶子节点考虑单点乘 $-1$。然后重置该点信息。

发现很好改。还是 $O(n+q\log n)$。

具体看代码。
## 代码
::::success[P8304 [CoE R4 D] 01 串]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,q;
string s;
struct node{int all,sum,pre,suf;}tree[N<<2];
node merge(node L,node R){
	node ans;
	ans.sum=L.sum+R.sum;
	ans.pre=max(L.pre,R.pre+L.sum);
	ans.suf=max(R.suf,L.suf+R.sum);
	ans.all=max({L.all,R.all,L.suf+R.pre});
	return ans;
}
void build(int p,int l,int r){
	int op=(s[l]=='0'?-1:1);
	tree[p]={op,op,op,op};
	if(l==r){tree[p].all=max(0,tree[p].all);return ;}
	int mid=l+r>>1;
	build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	tree[p]=merge(tree[p<<1],tree[p<<1|1]);
}
node query(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y) return tree[p];
	int mid=l+r>>1;
	if(y<=mid) return query(p<<1,l,mid,x,y);
	if(x>mid) return query(p<<1|1,mid+1,r,x,y);
	return merge(query(p<<1,l,mid,x,y),query(p<<1|1,mid+1,r,x,y));
}
signed main(){
	scanf("%d%d",&n,&q);cin>>s,s=' '+s;
	build(1,1,n);
	while(q--){
		int l,r;scanf("%d%d",&l,&r);
		node ans=query(1,1,n,l,r);
		int len=ans.all-ans.sum;
		if(len>=r-l+1) printf("-1\n");
		else printf("%d\n",r-l+1-len);
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/298021312)。
::::
::::success[P4786 [BalkanOI 2018] Election]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,q;
string s;
struct node{int all,sum,pre,suf;}tree[N<<2];
node merge(node L,node R){
	node ans;
	ans.sum=L.sum+R.sum;
	ans.pre=max(L.pre,R.pre+L.sum);
	ans.suf=max(R.suf,L.suf+R.sum);
	ans.all=max({L.all,R.all,L.suf+R.pre});
	return ans;
}
void build(int p,int l,int r){
	int op=(s[l]=='T'?-1:1);
	tree[p]={op,op,op,op};
	if(l==r){tree[p].all=max(0,tree[p].all);return ;}
	int mid=l+r>>1;
	build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	tree[p]=merge(tree[p<<1],tree[p<<1|1]);
}
node query(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y) return tree[p];
	int mid=l+r>>1;
	if(y<=mid) return query(p<<1,l,mid,x,y);
	if(x>mid) return query(p<<1|1,mid+1,r,x,y);
	return merge(query(p<<1,l,mid,x,y),query(p<<1|1,mid+1,r,x,y));
}
signed main(){
	scanf("%d",&n);cin>>s,s=' '+s;
	build(1,1,n);
	scanf("%d",&q);
	while(q--){
		int l,r;scanf("%d%d",&l,&r);
		node ans=query(1,1,n,l,r);
		printf("%d\n",ans.all-ans.sum);
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/298021658)。
::::
::::success[P12547 [UOI 2025] Simple Subsequence]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,q,a[N];
string s;
struct node{int all,sum,pre,suf;}tree[N<<2];
node merge(node L,node R){
	node ans;
	ans.sum=L.sum+R.sum;
	ans.pre=max(L.pre,R.pre+L.sum);
	ans.suf=max(R.suf,L.suf+R.sum);
	ans.all=max({L.all,R.all,L.suf+R.pre});
	return ans;
}
void build(int p,int l,int r){
	if(l==r){
		if(a[l]==1) tree[p]={1,1,1,1};
		else tree[p]={0,-1,0,0};
		return ;
	}
	int mid=l+r>>1;
	build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	tree[p]=merge(tree[p<<1],tree[p<<1|1]);
}
void update(int p,int l,int r,int x){
	if(l==r){
		a[l]*=-1;
		if(a[l]==1) tree[p]={1,1,1,1};
		else tree[p]={0,-1,0,0};
		return ;
	}
	int mid=l+r>>1;
	if(x<=mid) update(p<<1,l,mid,x);
	else update(p<<1|1,mid+1,r,x);
	tree[p]=merge(tree[p<<1],tree[p<<1|1]);
}
node query(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y) return tree[p];
	int mid=l+r>>1;
	if(y<=mid) return query(p<<1,l,mid,x,y);
	if(x>mid) return query(p<<1|1,mid+1,r,x,y);
	return merge(query(p<<1,l,mid,x,y),query(p<<1|1,mid+1,r,x,y));
}
signed main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++) scanf("%d",a+i);
	build(1,1,n);
	while(q--){
		int op,l,r,x;
		scanf("%d",&op);
		if(op==1) scanf("%d",&x),update(1,1,n,x);
		else{
			int l,r;scanf("%d%d",&l,&r);
			node ans=query(1,1,n,l,r);
    		int len=ans.all-ans.sum;
    		printf("%d\n",r-l+1-len);
		}
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/298107097)。
::::
爽飞！
