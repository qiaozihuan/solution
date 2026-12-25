提供一种相对简单的方法。
## 题解
显然，一系列合法的跳跃每次跃过的棋子 $k$ 一定是一个公差为 $-1$ 的等差数列，而且首项显然是棋子最初位置左边的第一个棋子。

所以我们考虑每次跳跃后，棋子的位置 $x$ 减去下一步应该要越过的棋子位置（称它为“距离”）。如果是合法跳跃，那么这个数字应该始终是正数。反过来，当这个数字始终是正数时，跳跃也是合法的。

由此，我们将问题转化为找到第一次“距离”为负数时跳跃了几次。我们观察“距离”的变化。设开始时的位置减去左边第一个棋子位置的值为 $d$，开始时左边棋子的位置为 $x_l$，设 $r_i=x_i-x_{i-1}$，于是有：

- 第零次跳跃后的“距离”：$d$。
- 第一次后：$r_l-d$。
- 第二次后：$r_{l-1}-(r_l-d)=r_{l-1}-r_l+d$。
- 第三次后：$r_{l-2}-(r_{l-1}-r_l+d)=r_{l-2}-r_{l-1}+r_l-d$。    
......

不难发现，整个“距离”的表达式是 $+r$，$-r$，$+r$，$-r$...的过程。那么我们把 $d$ 扔到不等式一边，奇偶分类讨论，随着 $l$ 的不断增大维护新的“距离”，查找第一个小于等于 $d$（或者 $-d$）的位置。

具体地，可以把询问离线，从 $1$ 开始枚举 $l$，$l$ 每增大 $1$ 时，就给维护“距离”的数据结构加 $tag$，并加入 $r_l$。查找第一个小于等于 $d$ 或 $-d$ 可以用单调栈维护，然后二分答案。

时间复杂度：$O(n+q\log n)$。

## 代码：
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,q,ans[300005];
int x[3000006];
signed rt;
pair<int,int>pr[300005];
int l1,r1,l2,r2;
int tag1,tag2;
pair<int,int>sta1[3000006],sta2[3000006];
int check1(int x){
	int l=l1,r=r1+1;
	sta1[r1+1].first=3e18;
	sta1[0].second=-1;
	while(l<r){
		int mid=l+r>>1;
		if(sta1[mid].first<=x)l=mid+1;
		else r=mid;
	}
	--l;
	return sta1[l].second;
}
int check2(int x){
	int l=l2,r=r2+1;
	sta2[r2+1].first=3e18;
	sta2[0].second=-1;
	while(l<r){
		int mid=l+r>>1;
		if(sta2[mid].first<=x)l=mid+1;
		else r=mid;
	}
	--l;
	return sta2[l].second;
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
// 	freopen("1.in","r",stdin);
	cin>>n>>q;
	for(int i=1;i<=n;++i)cin>>x[i];
	for(int i=1;i<=q;++i){
		cin>>pr[i].first;
		pr[i].second=i;
	}
	x[0]=-1e18;
	sort(pr+1,pr+q+1);
	int tp=0;
	l1=l2=1,r1=r2=0;
	for(int i=1;i<=q;++i){
		int y=pr[i].first;
		while(tp+1<=n and y>=x[tp+1]){
			++tp;
			if(tp&1){
				int pt=x[tp]-x[tp-1];
				tag1+=pt;
				while(l1<=r1 and sta1[r1].first>=pt-tag1)--r1;
				sta1[++r1]={pt-tag1,tp};
				tag2-=pt;
			}else{
				int pt=x[tp]-x[tp-1];
				tag2+=pt;
				while(l2<=r2 and sta2[r2].first>=pt-tag2)--r2;
				sta2[++r2]={pt-tag2,tp};
				tag1-=pt;
			}
		}
		int d=y-x[tp];
		if(d==0 or !tp){
			ans[pr[i].second]=0;
			continue;
		}
		if(tp&1){
			int qr=check1(d-tag1);
			qr=max(qr,check2(-d-tag2));
			if(qr==-1)ans[pr[i].second]=tp;
			else ans[pr[i].second]=tp-qr;
		}else{
			int qr=check1(-d-tag1);
			qr=max(qr,check2(d-tag2));
			if(qr==-1)ans[pr[i].second]=tp;
			else ans[pr[i].second]=tp-qr;
		}
	}
	for(int i=1;i<=q;++i)cout<<ans[i]<<'\n';
	return 0;
}
```
