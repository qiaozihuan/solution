# 题解：P4835 [JSOI2014] 学生选课

## 前置知识
2-SAT

强连通分量缩点

## 题意

有 $n$ 个学生，课程编号为 $0,1,2$。  
每个学生原来选了一门课 $a_i$。  
现在每个学生都必须换课，且不能换成原来的课，所以每个学生只剩另外两门课可选。  
每个学生会给出对其他 $n-1$ 个学生的好感度排名。  
若答案为 $T$，则学生 $i$ 新选的课上不能出现排名大于 $T$ 的学生。  
要求最小的 $T$。

## 思路

答案具有单调性。  
如果某个 $T$ 可行，那么更大的 $T$ 也一定可行。  
所以可以二分答案，每次判断当前 $T$ 是否可行。

固定 $T$ 后，对于每个学生 $i$，枚举他心中排名在 $T+1$ 到 $n-1$ 的学生 $j$。  
这些 $j$ 都不能和 $i$ 选同一门课。  
每个学生原本选了 $a_i$，且必须换课，所以只有两门课可选。  
记这两门课分别为第一门可选课和第二门可选课。  
于是每个学生相当于一个布尔变量，表示选第一门还是选第二门。  
这样就可以用 2-SAT 判断可行性。

设节点 $i+course\times n$ 表示学生 $i$ 选择课程 $course$。  
对于学生 $i$，真正可选的是第一门可选课节点和第二门可选课节点。  
这两个节点互为否定。  
若学生 $i$ 和 $j$ 不能同课，则要禁止他们选到同一门课。  
枚举四种可能重合的情况，并转为蕴含边。  
例如两人第一门可选课相同，则其中一人选第一门后，另一人只能选第二门。  
其他三种重合同理。  
建完图后跑 Tarjan 求强连通分量。  
对于每个学生 $i$，如果他的第一门可选课节点和第二门可选课节点在同一个强连通分量中，则当前 $T$ 不可行。  
否则当前 $T$ 可行。

## 时间复杂度

每次判断建图复杂度为 $O(n^2)$。求强连通分量为 $O(n+m)$，其中 $m=O(n^2)$。  
二分 $O(\log n)$ 次。  
总时间复杂度为 $O(n^2 \log n)$。  

## 代码参考
::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n;
const int maxn=3005;
int vis[maxn],low[maxn],dfn[maxn],cnt,scc[maxn],id,a[maxn];
stack<int> st;
vector<int> tr[maxn];
int val[maxn][maxn];
void tarjan(int u){
	dfn[u]=low[u]=++cnt;
	st.push(u);
	vis[u]=1;
	for(int next:tr[u]){
		if(!dfn[next]){
			tarjan(next);
			low[u]=min(low[u],low[next]);
		}
		else if(vis[next]) low[u]=min(dfn[next],low[u]);
	}
	if(dfn[u]==low[u]){
		++id;
		while(st.size()){
			int top=st.top();
			scc[top]=id;
			vis[top]=0;
			st.pop();
			if(top==u) break;
		}
	}
}
bool check(int T){
	for(int i=1;i<=3*n;i++) tr[i].clear();
	memset(low,0,sizeof(low)); 
	memset(dfn,0,sizeof(dfn)); 
	memset(vis,0,sizeof(vis));
	memset(scc,0,sizeof(scc));
	id=cnt=0; 
	while(st.size()) st.pop();
	for(int i=1;i<=n;i++){
		for(int t=T+1;t<n;t++){
			int j=val[i][t];
			int i1=(a[i]+1)%3,i2=(a[i]+2)%3,j1=(a[j]+1)%3,j2=(a[j]+2)%3;
			if(i1==j1){
				tr[i+i1*n].push_back(j+j2*n);
				tr[j+j1*n].push_back(i+i2*n);
			}
			if(i1==j2){
				tr[i+i1*n].push_back(j+j1*n);
				tr[j+j2*n].push_back(i+i2*n);
			}
			if(i2==j1){
				tr[i+i2*n].push_back(j+j2*n);
				tr[j+j1*n].push_back(i+i1*n);
			}
			if(i2==j2){
				tr[i+i2*n].push_back(j+j1*n);
				tr[j+j2*n].push_back(i+i1*n);
			}
		}
	}
	for(int i=1;i<=n*3;i++){
		if(!dfn[i]) tarjan(i);
	}
	for(int i=1;i<=n;i++){
		if((scc[i+n*((a[i]+1)%3)]==scc[i+n*((a[i]+2)%3)])) return 0;
	}
	return 1;
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		for(int j=1;j<n;j++){
			cin>>val[i][j];
		}
	}
	int l=0,r=n-1;
	while(l<r){
		int mid=l+r>>1;
		if(check(mid)) r=mid;
		else l=mid+1;
	}
	cout<<l;
	return 0;
}
```
::::
