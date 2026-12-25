考场没大样例随便猜结论坠机了。
### 题意
在一个 $n$ 个节点的有根树上会给出你一些节点的权值 $w_i$。这些节点的权值分别为 $1\sim n$，对于每个节点，如果他的权值已知，那么他父亲节点的权值一定也已知。每个节点的权值一定会小于它父亲节点的权值，试问能否确定哪些节点为哪些值。
### 思路
发现题目给你的条件能让你求出每个节点可能权值的上界，并且每个已知权值的节点的父亲节点的权值已知，于是我们考虑从根节点往下求出每个节点的权值上界。对于每个节点，如果他的权值已知，那么它的上界就等于他的权值，否则为他父亲的上界减一。

接下来考虑什么时候能确定这个节点的权值。我们假设每个节点的权值上界为 $r_i$，上界小于等于 $x$ 的节点个数为 $sum_i$。那么当 $sum_{r_i}-sum_{r_i-1}=1$ 且 $sum_{r_i}=r_i$ 时上界为 $r_i$ 是能确定为 $r_i$ 的。因为此时 $1\sim r_i-1$ 这些数字已经被那先上界小于等于 $r_i-1$ 的数给用完了，并且上界为 $r_i$ 的只有这一个点，所以它只能是 $r_i$。对于其他情况，如果 $sum_{r_i}-sum_{r_i-1}\ne 1$ 此时上界为 $r_i$ 的点不止一个，那么这两个点的权值一定可以交换，所以无法确定。如果 $sum_{r_i}\ne r_i$ 那么这个点可选的值的个数不为 $1$ 也无法确定。

最后注意求每个节点的上界时如果这个值已经被确定记得给他的上界减 $1$ 直到这个值没有被确定。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,root,sum[1000005],w[1000005],qaq[1000005],qwq;
bool vis[1000005];
vector<int>a[1000005];
void dfs(int p,int f,int r){//求上界
	if(w[p]){
		r=w[p];
	}
	else{
		while(vis[r]&&r){//这里的复杂度疑似有误，但可以预处理优化。
			r--;
		}
	}
	sum[r]++;
	qaq[p]=r;
	for(auto it:a[p]){
		if(it==f){
			continue;
		}
		dfs(it,p,r-1);
	}
}
int main(){
//	freopen("tree.in","r",stdin);
//	freopen("tree.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>qwq>>w[i];
		if(qwq==i){//找到根节点
			root=i;
			continue;
		}
		vis[w[i]]=1;
		a[qwq].push_back(i);
		a[i].push_back(qwq);
	}
	w[root]=n;//根节点的权值可能不确定。
	vis[n]=1;
	dfs(root,root,n);
	for(int i=1;i<=n;i++){//前缀和
		sum[i]+=sum[i-1];
	}
	for(int i=1;i<=n;i++){
		if((sum[qaq[i]]==qaq[i]&&sum[qaq[i]]-sum[qaq[i]-1]==1)||w[i]){
			cout<<qaq[i]<<'\n';
		}
		else{
			cout<<0<<'\n';
		}
	}
	return 0;
}
```
[AC 记录](https://www.luogu.com.cn/record/217495601)。
