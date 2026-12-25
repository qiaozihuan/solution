## 题目大意
给你一个 $N$ 个点，$M$ 条边的无向图，回答以下两种询问：

- 删除图上连接点 $C$ 和 $D$ 的一条边，问点 $A$ 和 $B$ 是否还连通。
- 删除图上点 $C$，问点 $A$ 和 $B$ 是否还连通。

## 前置知识

- **Tarjan**：[P3388 【模板】割点（割顶）](https://www.luogu.com.cn/problem/P3388)
- 无需 LCA。

## Solution

考虑使用 Tarjan 中 DFS 后的 $\operatorname{low}$ 以及 $\operatorname{dfn}$ 解决。

### 询问 $1$
不妨设 $\operatorname{dfn(C)} < \operatorname{dfn(D)}$。

那么，原询问的条件便可以转化为：边 $CD$ 是桥，且点 $A,B$ 有且只有一个在子树 $D$ 中。

而且我们知道，若边 $CD$ 是桥，那么就有 $\operatorname{low(D)} = \operatorname{dfn(D)}$。

最后判断一下点 $A,B$ 是否在子树 $D$ 中即可。具体实现也很简单，我们可以在 DFS 的过程中，当前节点的所有子节点全部深搜完后，记录目前的 $\operatorname{dfn}$ 值，记为 $l_{i}$。若节点 $x$ 在子树 $y$ 中，则一定满足：
$$\operatorname{dfn(y)} \le \operatorname{dfn(x)} \le l_{y}。$$

### 询问 $2$

若删除点 $C$ 后点 $A$ 和 $B$ 不连通，则点 $A$ 和 $B$ 有且只有一个在点 $C$ 的某个**脆弱子树** $D$ 中，即点 $D$ 在不经过其父节点的情况下，无法到达 $\operatorname{dfn}$ 值更小的点。也就是 $\operatorname{low(D) \ge \operatorname{dfn(C)}}$。

好，接下来看看怎么找出点 $A$ 和 $B$ 在点 $C$ 的那个子树中。

我们可以使用二分，在点 $C$ 的所有孩子（我们容易知道根据 DFS 的顺序，点 $C$ 的所有孩子的 $\operatorname{dfn}$ 值是**升序排列**的）中通过比较 $\operatorname{dfn}$ 值的办法，一步步缩小范围。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1e5+10;
//idx 为当前的 dfn 值 
int n,m,idx=0,q;
// last 数组即为上文提到的 l，记录其子树中最大的 dfn 值 
int dfn[N],low[N],last[N];
//存图 
vector <int> g[N];
//记录孩子 
vector <int> son[N];

int read(){
	int ans=0;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		//ans=ans*10+ch-'0';
		ans=(ans<<3)+(ans<<1)+ch-'0';
		ch=getchar();
	}
	return ans;
}  

void dfs(int k,int fa){
	dfn[k] = low[k] = ++idx;
	for(int x: g[k]){
		if(dfn[x]!=0){ //如果已经走过 
			if(x!=fa) low[k]=min(low[k],dfn[x]); //只要不是自己父节点 
			continue;
		}
		son[k].push_back(x);
		dfs(x,k);
		low[k]=min(low[k],low[x]);  //更新 low 值 
	}
	last[k]=idx;
}

bool judge(int x,int y){ //判断 x 是否是 y 的后代 ,且 x 在 y 的子树里 
	//cout<<x<<" "<<y;
	return dfn[x]>=dfn[y] && dfn[x]<=last[y];
}

int find(int x,int y){// 找 x 在 y 的哪一个子树里
	//不在子树中 
	if(dfn[x]<=dfn[y] || dfn[x]>last[y]) return 0; 
	//否则二分查找 
	int l=0,r=(int)son[y].size();
    while (l+1<r) {
    	int mid=(l+r)/2;
    	if (dfn[son[y][mid]] <= dfn[x]) l=mid;
    	else r=mid;
  	}
    return son[y][l];
}

int main(){
	n=read();m=read();
	for(int i=1;i<=m;i++){
		int u,v;
		u=read();v=read();
		g[u].push_back(v);
		g[v].push_back(u);
	}
	
	dfs(1,0);
	
	cin>>q;
	while(q--){
		int type,ans=0;
		type=read();
		if(type==1){
			int a,b,c,d;
			a=read();b=read();c=read();d=read();
			//令 d 为后代 
			if(dfn[c]>dfn[d]) swap(c,d);
			if(dfn[d]==low[d] && (judge(a,d) ^ judge(b,d))) ans=1; 
		}
		else{
			int a,b,c;
			a=read();b=read();c=read();
			//如果 a,b 有且只有一个在脆弱子树中 
			int d1=find(a,c),d2=find(b,c);
			if(d1 && low[d1]>=dfn[c] && !judge(b,d1)) ans=1;
			if(d2 && low[d2]>=dfn[c] && !judge(a,d2)) ans=1;
		}
		if(ans) cout<<"no\n";
		else cout<<"yes\n";
	}
	
	
	return 0;
} 
```

## 尾声

[AC 记录](https://www.luogu.com.cn/record/196574740)

Bye 2024 & Hello 2025!
