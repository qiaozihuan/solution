不太困难但写了 2h，退役一年后代码水平彻底没有了...

考虑对区间 $[l,r]$ 的操作，由题显然队首时刻为当前前缀最大值点，且最终队首就是区间 $[l,r]$ 的最大值点（中最靠左的），接下来抛开头不看，看看中间部分。

考虑 $x$ 什么时候进入最终队列且不是最大值。这要求：

1. $x$ 不能是前缀最大值
2. $x$ 后有一个元素 $y\le x$ 会执行题中操作 3，或者 $x$ 是末尾。

我们不管末尾，那么就是 $x$ 后有一个元素 $y\le x$ 满足 $x\sim y$ 之间的元素全都去更新队首。

设 $\forall i$，$x=a_i$ 后首个 $\le x$ 的数为 $a_{r_i}$，那么容易发现 $a_{r_i}$ 无论如何不可能更新队首（因为队首比 $x$ 大），因此必有上述 $y=a_{r_i}$，因此条件 2 就转化为了：

$r_i\le r$，且区间 $[l,r]$ 内，$i+1,i+2,\cdots,r_i-1$ 的元素均是前缀最大值，这进一步等价于 $i+1$ 是前缀最大值点，且 $a_{i+1}<a_{i+2}<\dots <a_{r_i-1}$，或者 $r_i=i+1$（此刻为空区间）。

那么令 $l_i$ 表示 $x=a_i$ 前首个 $\ge a_i$ 的数，那么区间 $[l,r]$ 内 $a_i$ 是前缀最大值 $\iff l>l_i$。

因此，上述两个条件就可以简写成：（设 $x=a_i$）
$$
l_i\le l\land (r_i=i+1\lor l>l_{i+1})\land (a_{i+1}<\cdots<a_{r_i-1})\land (r_i\le r)
$$
问题无非变成对 $[l,r]$ 内计数满足上述条件的 $i$ 的个数。不难注意到条件 $(a_{i+1}<\cdots<a_{r_i-1})$ 只和 $i$ 有关，可以线性的预处理，$l_i,r_i$ 只需要简单的单调栈就能求出，剩下两个区间条件则只需要把询问离线下来枚举 $r$，扫描线一下即可，复杂度 $O(n\log n+m)$。

另外需要注意的是，上述条件抛开头尾不谈（或许是致敬标题？），所以答案要加二，而头尾也有可能相同，所以也要额外判断一下答案是不是 $1$，这也很简单，这等价于区间单调增，预处理判一下就好了。

代码注释应该比较清晰了

```cpp
#include<bits/stdc++.h>
#define endl '\n' 
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define Rep(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
void chkmax(int &x,int y){if(x<y)x=y;}
const int N=5e5+5;
int n,m,a[N];
int nxt[N],lst[N],R[N];
int stk[N],top;
bool ok[N];
int ans[N];
vector<pair<int,int>>q[N];
int bit[N];//位移1位先
void add(int id,int v){for(id++;id<=n+2;id+=id&-id)bit[id]+=v;}
int sum(int id){int ans=0;for(id++;id;id-=id&-id)ans+=bit[id];return ans;}
vector<int>vec[N];
int main(){
	cin>>n>>m;
	rep(i,1,n)cin>>a[i];
	//考虑a[i]后第一个<=a[i]的数，这个数是要待在它后面的
	stk[0]=n+1;
	Rep(i,n,1){
		while(top&&a[stk[top]]>a[i])--top;
		nxt[i]=stk[top];
		stk[++top]=i;
	}
	//考虑a[i]前第一个>=a[i]的数，那么l在[lst[i]+1,i]内时i在单调栈内
	stk[0]=0,top=0;
	rep(i,1,n){
		while(top&&a[stk[top]]<a[i])--top;
		lst[i]=stk[top];
		stk[++top]=i;
	}
	//判断每个a[i]的[i+1,nxt[i]-1]是不是单调增的
	int mx=n;ok[n]=1;R[n]=n;
	Rep(i,n-1,1){
		ok[i]=(nxt[i]-1<=mx);
		if(a[i]>=a[i+1])mx=i;R[i]=mx;
	}
	//我们要判断a[i]能不能作为队伍内出现且不是最大值
	//这要求：首先要求lst[i]>=l，其次i+1~min(r,nxt[i]-1)都在单调栈内
	//也就是说：(nxt[i]==i+1||l>lst[i+1])&&lst[i]>=l&&ok[i]&&nxt[i]<=r，或者就是i是最后一个
	rep(i,1,m){
		int l,r;
		cin>>l>>r;
		q[r].push_back({i,l});
	}
	rep(i,1,n)if(ok[i])vec[nxt[i]].push_back(i);
	rep(r,1,n){
		for(auto i:vec[r])
			if(nxt[i]>i+1&&lst[i]>lst[i+1])add(lst[i+1]+1,1),add(lst[i]+1,-1);
			else if(nxt[i]==i+1)add(0,1),add(lst[i]+1,-1);
		for(auto [i,l]:q[r]){ans[i]=sum(l)+2;if(R[l]>=r)ans[i]=1;}
	}
	//额外：判断是不是只有一个
	rep(i,1,m)cout<<ans[i]<<endl;
	return 0;
}
```
