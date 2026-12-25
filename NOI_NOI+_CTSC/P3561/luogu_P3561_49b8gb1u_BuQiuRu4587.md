一种构造的方法。

首先是竞赛图，不难想到先求出一条这个竞赛图的哈密顿路径，然后将它缩点，不同的 SCC 把这个哈密顿路径划分成了若干个区间。

先简述一下如何求哈密顿路径，考虑对于一个长度为 $n-1$ 的哈密顿路径中添加节点 $n$，如果当前链的末尾到 $n$ 有边，直接接进去，如果 $n$ 到链开头有边，可以把 $n$ 设为开头，否则，我们一定可以在链上找到两个相邻的节点 $x,y$，满足存在边 $x\to n,n\to y$，把 $n$ 插入到它们之间即可，显然这是正确并且必然可以添加进去的。

现在的问题是，对于一个 SCC 中的点，每一个点都求出一个在这个 SCC 中的哈密顿路径。

首先我们找到其中的任何一条哈密顿路径，这是容易的，设链的开头是 $s$，我们把 $s$ 放到尽量考后的位置，具体来说，如果链末尾 $t$，存在边 $t\to s$，直接把 $s$ 插入到末尾，否则寻找链上最靠后的 $x,y$，满足存在边 $x\to s,s\to y$，将 $s$ 在这里插入即可。由于这些点在一个 SCC 中，所以这样的 $x,y$ 是一定可以找到的，这样不断的操作就一定可以求出以 SCC 中每一个点开头的哈密顿路径。

简单证明一下，我们只用说明初始链中末尾节点 $t$，可以找到以 $t$ 开头的哈密顿路径即可。

由于这是一个 SCC，必然存在 $x$ 满足 $t\to x$，那么假如我们找到了以 $x$ 开头的哈密顿路径即可证明，发现 $x+1\sim t$ 中的点在 $x$ 找到哈密顿路径后都有解了，不妨把这些点的连边合并到 $x$ 上，然后删掉这些节点，此时 $s\sim x$ 这些点显然还在一个 SCC 中，但是问题的规模已经减小了，我们可以一直把这个问题递归下去，直到问题变成 $s$ 开头的哈密顿路径，那么我们就证明完成了。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,e[2005][2005];
int sta[2005],top,vis[2005],dfn[2005],low[2005],D;
int col[2005],k;
void tar(int now){
	sta[++top]=now;
	vis[now]=1;
	dfn[now]=low[now]=++D;
	for(int u=1;u<=n;u++){
		if(!e[now][u]) continue;
		if(dfn[u]){
			if(vis[u]) low[now]=min(low[now],dfn[u]);
		}
		else{
			tar(u);
			low[now]=min(low[now],low[u]);
		}
	}
	if(low[now]==dfn[now]){
		k++;
		while(sta[top+1]!=now){
			col[sta[top]]=k;
			vis[sta[top]]=0;
			top--;
		}
	}
}
vector<int> ans[2005];
int main(){
	cin>>n;
	for(int i=2;i<=n;i++){
		for(int j=1;j<i;j++){
			int x;cin>>x;
			if(x) e[j][i]=1;
			else e[i][j]=1;
		}
	}
	vector<int> vec;
	for(int i=1;i<=n;i++){
		if(!vec.size()){
			vec.push_back(i);
			continue;
		}
		if(e[i][vec[0]]){
			vec.insert(vec.begin(),i);
			continue;
		}
		if(e[vec.back()][i]){
			vec.push_back(i);
			continue;
		}
		for(int j=1;j<(int)vec.size();j++){
			if(e[vec[j-1]][i]&&e[i][vec[j]]){
				vec.insert(vec.begin()+j,i);
				break; 
			}
		}
	}
	for(int i=1;i<=n;i++){
		if(!dfn[i]) tar(i);
	}
	memset(vis,0,sizeof(vis));
	for(int l=0;l<n;l++){
		int r=l;
		while(r+1<n&&col[vec[r+1]]==col[vec[l]]) r++;
		vector<int> t;
		for(int i=l;i<=r;i++) t.push_back(vec[i]);
		int num=0;
		while(num<r-l+1){
			if(!vis[t[0]]){
				num++;
				for(int u:t) ans[t[0]].push_back(u);
				vis[t[0]]=1;
			}
			if(num==r-l+1) break;
			int s=t[0];
			t.erase(t.begin());
			if(e[t.back()][s]){
				t.push_back(s);
				continue;
			}
			for(int i=t.size();i>=1;i--){
				if(e[s][t[i]]&&e[t[i-1]][s]){
					t.insert(t.begin()+i,s);
					break;
				}
			}
		}
		for(int i=l;i<=r;i++){
			for(int j=r+1;j<(int)vec.size();j++){
				ans[vec[i]].push_back(vec[j]);
			}
		}
		l=r;
	}
	for(int i=1;i<=n;i++){
		cout<<ans[i].size()<<' ';
		for(int u:ans[i]) cout<<u<<' ';
		cout<<'\n';
	}
}
```
