这题乍一看是一个类汉诺塔状物，这启发我们使用递归的思路肘飞这道题。

---
注意到题目的要求本质上就是让你对一个 $1 \sim n$ 的排列进行排序，但是有效率上的要求（操作不超过 $m$ 次）。

可以模仿快速排序的思路解决这个问题。


设 `sort(l,r,now,tar)` 表示在柱子 $now$ 顶端有数列 $l\sim r$ 的一个排列，将这个排列从小到大排序后放到柱子 $tar$ 上。

令 $mid=(r-l)/2$，将排列 $l\sim r$ 分为包含 $l\sim mid$ 的排列 $a$，包含 $(mid+1)\sim r$ 的排列 $b$。

分类讨论：
 1. $now$ 就是 $tar$。把 $a$ 和 $b$ 分别放到剩下的两个柱子 $t_a$ 和 $t_b$ 上，递归 `sort(l,mid,ta,now)`，`sort(mid+1,r,tb,now)`。
 2. $now$ 不是 $tar$。把 $a$ 放到柱子 $tar$ 上，把 $b$ 放到剩下的柱子 $t$ 上，递归`sort(l,mid,tar,tar)`，`sort(mid+1,r,t,tar)`。

很明显先把小的那一段放过去可以节省很多移动。

特别的，如果 $l=r$，把 $l$ 直接搬到 $tar$ 上。

在过程中统计方案就行了。

::::info[Code]
```
#include<iostream>
#include<string>
#include<stack>
#include<queue>
#define N 200010
using namespace std;
long long n,m;
stack<long long>st[4];
queue<long long>qx,qy;
void sort(long long l,long long r,long long now,long long tar){
	if(l==r){
		if(tar==now){
			return;
		}
		st[tar].push(st[now].top());
		st[now].pop();
		qx.push(now+1);
		qy.push(tar+1);
		return;
	}
	long long mid=(l+r)/2,tar1=(now+1)%3,tar2=(now+2)%3;
	if(tar!=now){
		tar1=tar;
		tar2=3-tar1-now;
	}
	while(!st[now].empty()){
		long long tk=st[now].top();
		if(tk<l||tk>r){
			break;
		}
		st[now].pop();
		qx.push(now+1);
		if(tk>mid){
			st[tar2].push(tk);
			qy.push(tar2+1);
		}
		else{
			st[tar1].push(tk);
			qy.push(tar1+1);
		}
	}
	if(tar!=now){
		sort(l,mid,tar1,tar1);
		sort(mid+1,r,tar2,tar1);
	}
	else{
		sort(l,mid,tar1,tar);
		sort(mid+1,r,tar2,tar);
	}
}
int main(){
//	freopen("1.in","r",stdin);
	ios::sync_with_stdio(0);
	cin.tie(0); 
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		long long t;
		cin>>t;
		st[0].push(t);
	}
	sort(1,n,0,0);
	cout<<qx.size()<<endl;
	while(!qx.empty()){
		cout<<qx.front()<<" "<<qy.front()<<endl;
		qx.pop();
		qy.pop();
	}
    return 0;
}
/*
1

32
*/
```
::::
