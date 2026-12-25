# 题目大意：
给你一张 $c$ 个点和 $t$ 条边的无向图，找出一条非空简单路径 $P=(v_1,v_2,...,v_p)$ 与两个点集 $A$ 和 $B$，要求：
* 任意 $i\in[1,p-1]$，顶点 $v_i$ 与 $v_{i+1}$ 之间都有一条边；
* $v_1,v_2,...v_p$ 两两不同；
* 路径上的顶点、集合 $A$ 中的顶点和集合 $B$ 中的顶点恰好构成图中所有顶点的一个划分；
* $\lvert A\rvert=\lvert B\rvert$；
* 不存在一条边的两个端点分别属于 $A$ 和 $B$。

# 思路：
考虑在原题上进行 DFS。

最开始，将所有节点分到 $A$ 集合。每进入一个节点，将其移出 $A$ 集合并加入 $P$ 集合；每离开一个节点，将其移出 $P$ 集合并加入 $B$ 集合。  
由于 DFS 的性质，可以知道 $A$ 集合与 $B$ 集合之间显然没有边相连。  
因为最开始 $\lvert A\rvert-\lvert B\rvert>0$，最后 $\lvert A\rvert-\lvert B\rvert<0$，且每次 $\lvert A\rvert-\lvert B\rvert$ 的值减少 $1$，所以必定有一时刻使得 $\lvert A\rvert=\lvert B\rvert$。  
则找到 $\lvert A\rvert=\lvert B\rvert$ 的这个时刻，即得到一种合法方案。  
注意：$P$ 集合中的点需按照 DFS 进入顺序输出。

# AC 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m;
vector<int> v[200010];
int f[200010];
vector<int> C[5],P;
int S_A,S_B,S_P,F;
void DFS(int x){
	f[x]=3;
	P.push_back(x);
	S_P++;S_A--;
	if(S_A==S_B){
		F=1;
		return;
	}
	for(int y:v[x]){
		if(f[y]!=1) continue;
		DFS(y);
		if(F==1) return;
	}
	f[x]=2;
	P.pop_back();
	S_P--;S_B++;
	if(S_A==S_B){
		F=1;
		return;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) f[i]=1;
	S_A=n;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	DFS(1);
	for(int i=1;i<=n;i++){
		C[f[i]].push_back(i);
	}
	cout<<S_P<<" "<<S_A<<"\n";
	for(int i=0;i<S_P;i++) cout<<P[i]<<" ";cout<<"\n";
	for(int i=0;i<S_A;i++) cout<<C[1][i]<<" ";cout<<"\n"; 
	for(int i=0;i<S_B;i++) cout<<C[2][i]<<" ";cout<<"\n"; 
	return 0;
}
```
