好题。

考虑怎么算答案，我们考虑在某一列算最多有多少个数和前面一列的一块消除，那么答案就是 $n^2-\displaystyle\sum_{i=2}^{n}lcs(a_{i-1},a_i)$。其中 $lcs(x,y)$ 表示 $x,y$ 的最长公共子序列，$a_i$ 表示第 $i$ 列的序列。

于是我们直接做时间复杂度就是 $O(n^3)$ 的。

考虑优化，发现数据是随机的，也就是每种颜色在某一列的期望个数就是 $O(1)$ 个，那么我们直接将一列映射到另一列上做最长上升子序列即可。

期望时间复杂度为 $O(n^2\log n)$，实际常数很小。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1005;
int n,a[Maxn][Maxn];
vector<int>g[Maxn];
int t[Maxn];
inline void add(int x,int d){
	for(;x<=n;x+=x&-x)t[x]=max(t[x],d);
}
inline int query(int x){
	int res=0;
	for(;x;x-=x&-x)res=max(res,t[x]);
	return res;
}
int main(){
	n=read();int ans=n*n;
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)a[j][n-i+1]=read();
	for(int i=2;i<=n;i++){
		for(int j=1;j<=n;j++)g[j].clear(),t[j]=0;
		for(int j=1;j<=n;j++)g[a[i][j]].emplace_back(j);
		for(int j=1;j<=n;j++)sort(g[j].begin(),g[j].end(),[&](int a,int b){return a>b;});
		int res=0;
		for(int j=1;j<=n;j++){
			for(int k:g[a[i-1][j]]){
				int tmp=query(k-1)+1;res=max(res,tmp);
				add(k,tmp);
			}
		}ans-=res;
	}printf("%d\n",ans);
	return 0;
}


```
