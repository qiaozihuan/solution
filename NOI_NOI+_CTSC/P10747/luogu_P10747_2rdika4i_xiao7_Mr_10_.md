首先我们观察一下问题形式，发现策略一定是去偷 $x$ 个人的家然后找另外的 $x$ 个人调节赎罪，判断偷的钱是否足够调停。这种情况下，我们如果不去偷选择的 $x$ 家里面最穷的那一家，则需要放弃找调节的那 $x$ 个中最贵的那一个。

容易发现此时的策略是偷 $x-1$ 个人的合法方案，如果这个方案本身不合法，则倒着再增加人数后 $x$ 方案也是不合法的，换句话说**答案具有单调性**，现在我们需要二分答案并设计检查函数，使得能够判断选了 $x$ 个人是否合法。 

考虑贪心策略，假设有两个人 $x,y$ 我们的策略可以是：

1. 偷 $x$ 的家然后找 $y$ 调停，收益是 $m_x - p_y$。

2. 偷 $y$ 的家然后找 $x$ 调停，收益是 $m_y - p_x$。

即策略一更优秀时，满足 $m_x - p_y \ge m_y - p_x$，移项得到 $m_x+p_x \ge m_y +p_y$，按照这个规则对二元组排序。

容易发现，此时存在一个分段点 $i$ 使得我们会从 $[1,i]$ 中选 $x$ 个人偷家，从 $[i+1,n]$ 中选 $x$ 个人调停。贪心维护偷家的最大贡献，即前 $x$ 大之和，同理调停的最小代价是前 $x$ 小之和，使用优先队列维护每个前后缀的对应信息即可。

时间复杂度 $O(n \log n^2)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5;
struct Point{
	int x,y;
}a[N];
bool cmp(Point x,Point y){
	return x.x+x.y>y.x+y.y;
}
int n,sum1,sum2,f[N],g[N];
priority_queue <int,vector<int>,greater<int> > q1;
 priority_queue <int,vector<int>,less<int> > q2;
bool check(int lim){
	while(!q1.empty())q1.pop();
	while(!q2.empty())q2.pop();
	sum1=sum2=0;
	for(int i = 1;i <= n;i++){
		if(!q1.size())sum1+=a[i].x,q1.push(a[i].x);
		else{
			if(q1.size()<lim)sum1+=a[i].x,q1.push(a[i].x);
			else if(q1.top()<a[i].x)sum1-=q1.top(),q1.pop(),q1.push(a[i].x),sum1+=a[i].x;
		}
		if(q1.size()==lim)f[i]=sum1;
	}
	for(int i = n;i >= 1;i--){
	 	if(!q2.size())sum2+=a[i].y,q2.push(a[i].y);
	 	else{
	 		if(q2.size()<lim)sum2+=a[i].y,q2.push(a[i].y);
	 		else if(q2.top()>a[i].y)sum2-=q2.top(),q2.pop(),sum2+=a[i].y,q2.push(a[i].y);
		 }
		 if(q2.size()==lim)g[i]=sum2;
	}
	for(int i = lim;i <= n-lim;i++)if(f[i]>=g[i+1])return 1;
	return 0;
}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i++)cin >> a[i].x;
	for(int i = 1;i <= n;i++)cin >> a[i].y;
	sort(a+1,a+n+1,cmp);
	int l = 0,r = n/2,ans = 0;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)){
			ans=mid;
			l=mid+1;
		}else r=mid-1;
	}cout << ans;
	return 0;
}
/*
为啥不能不吃牛肉
二分答案 
首先我们的策略肯定是偷x的钱,然后找y说给x赎罪 
嗯，然后显然此时我是一头极品嘻嘻象!
贪心比较x->y,y->x
然后发现x->y执行等价mx+px>my+qy
排序，求前后缀 第x大/小，枚举分界点，做到优雅端庄自信美丽大方的O(nlogn) check
然后做完了，你问我是谁，我是嘻象市负责人【邪恶天然水滴鱼】刑警张笨儿。 
*/
```
