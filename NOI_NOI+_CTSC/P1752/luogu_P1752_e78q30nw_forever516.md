# 题意
题意清晰，不再赘述。

# 解法
首先，我们先考虑题目要求将所有菜都吃过一遍的最小天数，那么贪心的来想重复吃一定不优，限制宽泛的人将限制窄的人的菜吃了也一定不优，因为这样总会有人没菜吃。为了充分发挥劳动力的作用，尽量所有人能吃就都要吃，这样才可以更早达到目标！

其次，发现这个就是求最少周数可以吃最多的菜，我们希望可以吃完 $m$ 种。这个可以考虑二分，那么判断函数怎么写？

再次考虑贪心，对于要求高的人，尽量让他吃符合他要求的尽量低美味度且价格尽量高的菜，这样便于把好菜留给更高要求的人吃，把价格低的菜留给更贫穷的人。

将这些菜按美味度降序排序，将高要求的人按要求降序排序，这样可以尽可能满足！当这些高要求的人选完二分算的 $k$ 周，剩下的菜就只能给贫穷的人和没要求的人（大胃袋）吃，而贫穷的人同理，将剩下的菜再次排序整理，变得和贫穷程度相同的升序算。

最后还剩下一些菜，证明这些菜只有两个可能，要么留给没要求的人（大胃袋）吃，要么天数太少不够吃。至此，二分的判断函数完毕。

代码不难得到：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i++)
#define pb push_back
const int N=5e5+10;
int n,m,p,q,low[N],hi[N],l=1,r,res=-1;
struct node{
	int d,p;
	bool operator<(const node&x)const{return p==x.p?x.d>d:x.p>p;}
}veg[N];
bool cmp1(const node&x,const node&y){return x.d>y.d;}
bool cmp2(const node&x,const node&y){return x.p<y.p;}
priority_queue<node>que;
vector<node>ans;
bool ck(int k){
	int id=1,cnt=0,popcnt=0;ans.clear();
	while(!que.empty())que.pop();
	F(i,1,p){
		while(id<=m&&veg[id].d>=low[i])que.push(veg[id]),id++;
		for(int j=1;j<=k&&!que.empty();j++,que.pop());
	}
	while(!que.empty())ans.pb(que.top()),que.pop();
	F(i,id,m)ans.pb(veg[i]);
	sort(begin(ans),end(ans),cmp2);
	F(i,1,q)for(int j=1;j<=k&&cnt<ans.size()&&ans[cnt].p<=hi[i];j++,cnt++);
	return ((n-p-q)*k+cnt>=ans.size());
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>p>>q,r=m;
	F(i,1,m)cin>>veg[i].d>>veg[i].p;
	F(i,1,p)cin>>low[i];
	F(i,1,q)cin>>hi[i];
	sort(veg+1,veg+m+1,cmp1);sort(low+1,low+p+1,greater<int>{});sort(hi+1,hi+q+1);
	while(l<=r){
		int mid=(l+r)>>1;
		if(ck(mid))res=mid,r=mid-1;
		else l=mid+1; 
	}
	cout<<res<<"\n";
	return 0;
}
```

至于时间复杂度，二分加上判断函数需要用堆，是 $O(m \log^2m)$。
