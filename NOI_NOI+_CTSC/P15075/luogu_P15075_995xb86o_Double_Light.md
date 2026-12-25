大区做法。

猜测一下 $\sum_{i=1}^n|p_i-q_i|$ 可以取到下界 $n$ 附近，发现唯一可以凑到 $n$ 的构造是相邻两个一组，交换 $x$ 和 $x+1$。这样 $n$ 是偶数时唯一的合法最近错排可以直接确定。例如 $1,2,3,4,\dots n$ 会变成 $2,1,4,3,\dots,n,n-1$。

考虑 $n$ 是奇数，发现可以把其中某三个数凑成一组，其余依然两两配对，这样 $\sum_{i=1}^n|p_i-q_i|$ 可以取到 $n+1$。对于配对的三个数 $x,x+1,x+2$（$x$ 显然必须是奇数），它们最终会变成 $x+1,x+2,x$ 或 $x+2,x,x+1$ 两种情况。那么最终合法的最近错排其实只有 $O(n)$ 种。

考虑用二元组 $(x,1/2)$ 描述一个错排，表示将 $x,x+1,x+2$ 三个数配对，其余两两配对，并且这三个数最终会变成上面两种情况中的哪一种。那么直接把这 $O(n)$ 个二元组排序。

考虑如何判断两个错排的字典序。假设错排 $A=(x,f_1),B=(y,f_2)$，不妨设 $x\leq y$，那么两个错排的所有小于 $x$ 或大于 $y+2$ 的元素所在位置应该是完全相同的。发现一件事情，如果某个元素 $i$ 满足 $x+2<i<y$，在两个错排中一个 $i$ 与 $i-1$ 配对，一个与 $i+1$ 配对，因此原排列中 $i$ 所在位置一个是 $i-1$ 一个是 $i+1$，它们显然是不相同的。而对于 $x\sim x+2$ 或者 $y\sim y+2$，它们最多只有一个元素相同，因此在所有 $i\in[x,y+2]$ 中，最多只有两个 $i$ 在原排列中的位置，使得这个位置在两个错排中对应的值是相同的。

因此对于上面的两个错排 $A,B$，我们寻找到最靠前的位置 $i_1$，满足在原排列上 $a_{i_1}\in[x,y+2]$，判断 $A$ 和 $B$ 在这个位置上的大小关系；如果相等则找第二靠前的位置 $i_2$；还相等则找第三靠前的位置 $i_3$。根据上面的结论，这三个位置中至少有一个不相同，因此可以比较出来。可以用一棵线段树维护区间最大、次大、第三大。

一个小问题是如何判断一个错排在某个位置上的值。看一看原排列上这个位置的值 $a_i$，分讨一下 $a_i<x,a_i>x+2$ 和 $x\leq a_i\leq x+2$ 即可。

时间复杂度 $O(n\log^2 n)$。代码量较大。

```cpp
#include<iostream>
#include<algorithm>
#define mid ((l+r)/2)
using namespace std;
int T;
int n,k;
int a[200005];
int id[200005];
struct node{
	int x,type;
}b[400005];
int idx;
struct SGT{
	int min1[800005],min2[800005],min3[800005];
	void pushup(int x){
		int tmp[7];
		tmp[1]=min1[2*x];tmp[2]=min1[2*x+1];
		tmp[3]=min2[2*x];tmp[4]=min2[2*x+1];
		tmp[5]=min3[2*x];tmp[6]=min3[2*x+1];
		sort(tmp+1,tmp+6+1);
		min1[x]=tmp[1];min2[x]=tmp[2];min3[x]=tmp[3];
	}
	void build(int x,int l,int r){
		if(l==r){
			min1[x]=id[l];
			min2[x]=min3[x]=1e9;
			return ;
		}
		build(2*x,l,mid);
		build(2*x+1,mid+1,r);
		pushup(x);
	}
	pair<int,int> query1(int x,int l,int r,int from,int to){
		if(from<=l&&r<=to){
			return {min1[x],min2[x]};
		}
		pair<int,int>ans={1e9,1e9};
		if(from<=mid){
			pair<int,int>p=query1(2*x,l,mid,from,to);
			ans=p;
		}
		if(to>mid){
			pair<int,int>p=query1(2*x+1,mid+1,r,from,to);
			if(p.first<ans.first){
				ans.second=min(ans.first,p.second);
				ans.first=p.first;
			}
			else if(p.first<ans.second)ans.second=p.first;
		}
		return ans;
	}
	pair<int,pair<int,int> >query(int x,int l,int r,int from,int to){
		if(from<=l&&r<=to){
			return {min1[x],{min2[x],min3[x]}};
		}
		int qwq=0;
		int tmp[7];
		for(int i=1;i<=6;i++)tmp[i]=1e9;
		if(from<=mid){
			pair<int,pair<int,int> >p=query(2*x,l,mid,from,to);
			tmp[++qwq]=p.first;
			tmp[++qwq]=p.second.first;
			tmp[++qwq]=p.second.second;
		}
		if(to>mid){
			pair<int,pair<int,int> >p=query(2*x+1,mid+1,r,from,to);
			tmp[++qwq]=p.first;
			tmp[++qwq]=p.second.first;
			tmp[++qwq]=p.second.second;
		}
		sort(tmp+1,tmp+qwq+1);
		return {tmp[1],{tmp[2],tmp[3]}};
	}
}A;
int solve(node x,int p){
	if(x.x<=a[p]&&x.x+2>=a[p]){
		if(x.type==1){
			if(a[p]==x.x||a[p]==x.x+1)return a[p]+1;
			else return a[p]-2;
		}
		if(x.type==2){
			if(a[p]==x.x)return a[p]+2;
			else return a[p]-1;
		}
	}
	if(a[p]<x.x){
		if(a[p]%2==1)return a[p]+1;
		else return a[p]-1;
	}
	if(a[p]>x.x+2){
		if(a[p]%2==1)return a[p]-1;
		else return a[p]+1;
	}
}
bool cmp(node x,node y){
	int l=min(x.x,y.x),r=max(x.x+2,y.x+2);
	pair<int,int>p1=A.query1(1,1,n,l,r);
	int AA=p1.first,BB=p1.second;
	if(solve(x,AA)!=solve(y,AA))return solve(x,AA)<solve(y,AA);
	if(solve(x,BB)!=solve(y,BB))return solve(x,BB)<solve(y,BB);
	int CC=A.query(1,1,n,l,r).second.second;
	return solve(x,CC)<solve(y,CC);
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--){
		idx=0;
		cin>>n>>k;
		for(int i=1;i<=n;i++){
			cin>>a[i],id[a[i]]=i;
		}
		A.build(1,1,n);
		if(n%2==0){
			if(k>1){
				cout<<-1<<'\n';
				continue;
			}
			for(int i=1;i<=n;i+=2){
				swap(a[id[i]],a[id[i+1]]);
			}
			for(int i=1;i<=n;i++)cout<<a[i]<<' ';
			cout<<'\n';
			continue;
		}
		for(int i=1;i+2<=n;i+=2){
			b[idx+1].x=i,b[idx+1].type=1;
			b[idx+2].x=i,b[idx+2].type=2;
			idx+=2;
		}
		if(idx<k){
			cout<<-1<<'\n';
			continue;
		}
		sort(b+1,b+idx+1,cmp);
		int t=b[k].type;
		int now=1;
		while(now<=n){
			if(now==b[k].x){
				if(t==1)a[id[now]]++,a[id[now+1]]++,a[id[now+2]]-=2;
				if(t==2)a[id[now]]+=2,a[id[now+1]]--,a[id[now+2]]--;
				now+=3;
			}
			else swap(a[id[now]],a[id[now+1]]),now+=2;
		}
		for(int i=1;i<=n;i++){
			cout<<a[i]<<' ';
		}
		cout<<'\n';
	}
	return 0;
}
```
