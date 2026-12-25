如果我们知道这 $\binom{n}{2}$ 个对的相对大小关系，我们就可以轻松解出所有数。

考虑对所有对建图，有绝对大小关系的从小到大连边，注意只连限制最紧的边，这样可以化简图结构。

具体就是在不出界且 $i<j$ 的情况下连边：$(\{i,j\},\{i+1,j\})$，$(\{i,j\},\{i,j+1\})$。

容易得出这个相对大小关系排列一定是一个合法拓扑序。

考虑拓扑序产生多解的原因是我们同时有两个以上当前入度为 $0$ 的点在队列中，我们需要钦定这些点的大小关系。

画一张 $n=5$ 或 $6$ 的图模拟一下，你就会发现：

第一个肯定是 $(1,2)$，第二个肯定是 $(1,3)$，然后第一次产生同时两个入队的时候是 $(1,4)$ 和 $(2,3)$。

此时分类讨论：

如果 $(2,3)$ 应该是第三个，那么此时可以解出 $x_1,x_2,x_3$ 的值。然后第四个一定是 $(1,4)$ 又可以解出来 $x_4$……。

在这之后，虽然队列中仍可能存在多个点等待扩展，但是只有一个二元组中有未知数，其余都是已知数，他们的排名是确定的。

因此可以直接把他们的值和排序后的给定数组做双指针踢掉相同的值，第一个不同的位置就是含未知二元组的排名。

然后我们就能确定这个未知数。

以此类推我们可以确定所有未知数。

如果 $(1,4)$ 是第三个，我们什么也得不到，而且还需要继续比较 $(1,5),(2,3)$，如果仍是 $(1,5)$ 小，需要继续比较 $(1,6),(2,3)$……

但是可以发现的是一旦确定了 $(2,3)$ 的值，按照刚刚说的做法可以直接推出剩下的所有值。

因此我们得出最终结论：只要确定了 $(2,3)$ 的排名，即可确定剩下的所有值。

因此直接枚举 $(2,3)$ 的排名即可，模拟拓扑排序后得出数列再检验就行了。

注意去重。


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> PII;
typedef pair<int,PII> PIII;
const int N=3e2+10,M=1e3+10;
int a[N];
int n,m;
int s[N*N];
vector<int> ans[N];
int tot;
set<vector<int>> Set;
bool st[N][N];

priority_queue<PIII,vector<PIII>,greater<PIII>> q;
void upd(int i,int j,int k)
{
	if(j+1<k && !st[i][j+1]) q.push({a[i]+a[j+1],{i,j+1}}),st[i][j+1]=true;
	if(i+1<j && !st[i+1][j]) q.push({a[i+1]+a[j],{i+1,j}}),st[i+1][j]=true;
}

bool check(int k)
{
	memset(a,0,sizeof a),memset(st,0,sizeof st);
	a[1]=s[1]+s[2]-s[k];a[1]/=2;
	a[2]=s[1]-a[1],a[3]=s[2]-a[1];
	for(int j=3;j<k;j++) a[j+1]=s[j]-a[1];
	int cur=k+1,now=k+1;//下一个的和，待确定的未知数
	
	upd(2,3,now);
	while(now<=n)
	{
		while(q.size() && q.top().first==s[cur])
		{
			auto tp=q.top();
			int i=tp.second.first,j=tp.second.second;
			q.pop();
			upd(i,j,now);
			cur++;
		}
		a[now]=s[cur]-a[1];
		upd(1,now,now+1);
		now++,cur++;
	}
	while(q.size()) q.pop();
	for(int i=1;i<=n;i++) 
	{
		if(a[i]<=0) return false;
		if(i>1 && a[i]<a[i-1]) return false;
	}
	vector<int> S;
	for(int i=1;i<=n;i++) 
	{
		for(int j=i+1;j<=n;j++)
		{
			S.push_back(a[i]+a[j]);
		}
	}
	sort(S.begin(),S.end());
	int i=1;
	for(auto v:S) 
	{
		if(s[i]!=v) return false;
		i++;
	}
	return true;
}

signed main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	
	cin>>n;
	m=n*(n-1)/2;
	for(int i=1;i<=m;i++) cin>>s[i];
	
	sort(s+1,s+1+m);
	
	for(int i=3;i<=n;i++) 
	{
		if(i>3 && s[i]==s[i-1]) continue;
		if(check(i))
		{
			tot++;
			for(int j=1;j<=n;j++) ans[tot].push_back(a[j]);
		}
	}
	
	cout<<tot<<"\n";
	for(int i=1;i<=tot;i++)
	{
		for(auto v:ans[i]) cout<<v<<" ";
		cout<<"\n";
	}
	return 0;
}
```
