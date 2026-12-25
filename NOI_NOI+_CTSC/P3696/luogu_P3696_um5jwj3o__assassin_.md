# 思路：
将中场时的团体看作左括号，将结束时的团体看作右括号，将学校看作颜色，按照人气值排序，若人气值相同，先放左括号，再放右括号。若排序后的括号序不合法，则直接输出 `-1`。

若排序后的括号序合法，那么我们将其从头到尾遍历一遍：
  * 若为左括号，则放入对应颜色的栈里面；
  * 若为右括号且对应颜色的栈不为空，则将其与栈顶的左括号配对，并用数组记录此左括号与右括号所配对的位置。

这样下来，我们将会剩下两种类型的括号：  
  1. 未匹配的左括号；
  2. 未匹配的右括号。

显然后者必须修改颜色，但具体与哪一个左括号匹配，便是接下来的内容。
>假设我们此时查询到了一个没有匹配的右括号 $i$，若：
>>1. 此时前面有一个未匹配的左括号，则将该右括号的颜色改为此左括号的颜色并匹配。
>>2. 此时前面没有未匹配的左括号，则将一对已匹配的两个括号拆散，设这两个分别为 $l$ 和 $r$，其中满足 $l<i<r$。然后修改 $i$ 的颜色并令 $l$ 与 $i$ 配对，并将 $r$ 设为未匹配。
>
>可以发现，每一次处理未匹配的右括号时，都将修改其的颜色，所以答案就是处理未匹配的右括号的次数。
>:::warning[注意]
>答案并不等于第一次匹配完后剩余的右括号数，因为处理时会拆散之前的组合并产生新的未匹配的右括号！！
>:::

知道了如何处理，那么就来具体讲讲如何计算答案。  
首先我们需要一个大根堆，然后从头到尾进行遍历，若遍历到了：
1. 未匹配的左括号，那么将一个极大值极大值加入堆中，说明有可匹配的左括号。
2. 已匹配的左括号，那么将此左括号匹配的右括号的位置加入堆中，方便后面处理。
3. 未匹配的右括号，那么答案加 $1$。若堆顶为极大值，则标为已匹配，否则拆散堆顶右括号所在的组合。都处理完后弹出堆顶。
4. 已匹配的右括号，无需处理，直接跳过。

最后直接输出答案即可。

# 代码：
```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
const int INF=1e9+10;
int n,ans,S;
struct Node{
	int x,y;
	int f;
}a[500010];
bool cmp(Node x,Node y){
	if(x.x==y.x) return x.f<y.f;
	return x.x<y.x;
}
int f[500010];
vector<int> c[200010];
priority_queue<int> q;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i].y>>a[i].x,a[i].f=1;
	for(int i=n+1;i<=2*n;i++) cin>>a[i].y>>a[i].x,a[i].f=2;
	sort(a+1,a+2*n+1,cmp);
	for(int i=1;i<=2*n;i++){
		if(a[i].f==1){
			c[a[i].y].push_back(i);
			S++;
		}
		else{
			if(c[a[i].y].size()){
				f[c[a[i].y].back()]=i;
				f[i]=c[a[i].y].back();
				c[a[i].y].pop_back();
			}
			S--;
		}
		if(S<0){
			cout<<-1;
			return 0;
		}
	}
	for(int i=1;i<=2*n;i++){
		if(a[i].f==1){
			if(f[i]) q.push(f[i]);
			else q.push(INF);
		}
		else{
			if(f[i]) continue;
			if(q.top()==INF) f[i]=1,q.pop();
			else{
				f[i]=f[q.top()];
				f[f[q.top()]]=i;
				f[q.top()]=0;
				q.pop();
			}
			ans++;
		}
	}
	cout<<ans;
	return 0;
}
```
