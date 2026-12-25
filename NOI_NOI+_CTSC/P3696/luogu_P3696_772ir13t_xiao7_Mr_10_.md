很优秀的题，现在很多比赛的题可能都没有这么好的质量。

首先，逐一对应这件事情其实很耐人寻味。中场人气排行表中要对上修改后的赛后人气排行表，一类数匹配另一类，这个东西其实可以看做括号匹配问题，这样就不需要在意某个元素的具体身份。

一个简单的想法是把中场的所有人看做左括号，赛后的所有人看做右括号，按照权值为第一关键字，括号类别为第二关键字，从小到大排序。并把匹配的同色括号全部剔除，并且扔到一个集合里面待用。

剩下的括号我们只能通过动右括号使其合法。考虑把之前**删除的一对匹配括号**拿出来，一个匹配的括号对之中的右括号明显可以和左括号匹配，原来匹配上的那个右括号就失配了，由于我们是在做调整，不在意相关信息，所以可以看做讲一个右括号**向后进行移动**。

此时我们可以对一个前缀维护可以移动到的集合，遇到一个右括号我们就直接移动最远能移动到的位置就可以了（注意这里操作不分先后，意味着一个位置上可能有很多个待匹配的右括号，但是这不影响正确性。）这里使用一个大根堆维护，每次扫到 $i$ 就把左端点对于为 $i$ 的匹配的右端点都加进去，每次用本质就是取堆顶。

然后我们来处理如何判断右括号是否已经匹配的问题，本质上就是存在一个左括号在右括号的前面，不妨把左括号统一看做为极大值，如果堆顶是这个值就说明有一个左括号可以匹配，加入即可。遇到左括号就把它当做极大值加入堆顶。

时间复杂度的正确性可以从总量来分析，看似我们一直在移动但是实际上有效移动次数只有总括号数加区间数，这个东西的总量显然是 $O(n)$ 的，所以时间复杂度就是 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll __int128
const int N=4e5+5,inf=1e9+91;
struct Point{
	int op,x,val;
}wt[N];
int n,x,y,a[N],len,vis[N],p[N],ans,col[N];
bool cmp(Point x,Point y){
	if(x.val==y.val)return x.op<y.op;
	return x.val<y.val;
}
priority_queue<int> q;
vector<int> st[N];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i++)cin >> x >> y,wt[++len]={0,x,y};
	for(int i = 1;i <= n;i++)cin >> x >> y,wt[++len]={1,x,y};
	sort(wt+1,wt+len+1,cmp);
	for(int i = 1;i <= len;i++){
		if(!wt[i].op)st[wt[i].x].push_back(i);
		else if(st[wt[i].x].size()){
			int now=st[wt[i].x].back();
			st[wt[i].x].pop_back();
			vis[i]=vis[now]=1;
			p[now]=i;
		}
	}
	for(int i = 1;i <= len;i++){
		if(!vis[i]&&wt[i].op){
			col[i]++;
			ans++;
		}
	}
	for(int i = 1;i <= len;i++){
		if(p[i])q.push(p[i]);
		if(!vis[i]&&!wt[i].op)q.push(inf);
		while(col[i]){
			int now=q.top();q.pop();
			if(now!=inf)col[now]++,ans++;
			col[i]--;
		}
	}cout << ans;
	return 0;
}
/*

*/
```
